# Inference. What happens when a model answers

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**Inference means using a trained model to produce an output.**

When you ask “Name the capital of France,” a language model scores possible continuations. A rule chooses one **token** (a piece of text, such as a word, part of a word, or punctuation). The choice becomes part of the input for the next prediction. Throughout the reply, the model uses the same **weights**, the numbers it learned during training.

Why start here? Everything you notice when you use a chatbot follows from this loop. The reply appears a little at a time because the model produces it one token at a time. A long answer costs more because every token is another run of the model. And the model seems to remember your last message only because the application sends that message again. The four Inference articles after this one each zoom in on one part of the loop, and this article is the map.

The whole article follows one tiny conversation: “Name the capital of France,” the reply “Paris.”, and the follow-up “Which river runs through that city?”

[**Prerequisites:** Tokens, weights, and scores](#prerequisites-tokens-weights-and-scores)

**The four questions:**

1. [How does the model build a reply?](#1-how-does-the-model-build-a-reply)
2. [How does a follow-up question get its context?](#2-how-does-a-follow-up-question-get-its-context)
3. [Four ways to look at the same request](#3-four-ways-to-look-at-the-same-request)
4. [What do inference engineers measure?](#4-what-do-inference-engineers-measure)

[**Advanced:** Timing a streamed reply](#advanced-timing-a-streamed-reply)

## Prerequisites: Tokens, weights, and scores

Three words carry this article.

1. **Token.** A model does not read letters or whole sentences. A tokenizer cuts text into tokens and gives each one an integer ID from the model’s **vocabulary**, the fixed list of tokens it knows. Llama 3’s vocabulary has about 128,000 tokens. In this article, count `Paris` as one token and the period as another. [Internals. Tokens and tokenization](../Internals.%20Tokens%20and%20tokenization/Readme.md) shows real splits.
2. **Weights.** The billions of numbers that training set. While the model answers, they never change. If you think in Java, they are like `static final` data loaded once when the class loads. Every request reads them, and no request writes them.
3. **Scores.** One run of the model, called a **forward pass**, ends with one score for every token in the vocabulary. A higher score means “more likely to come next.” These raw scores are called **logits** ([Logit](../Logit/Readme.md)), and **softmax** turns them into probabilities that add up to 1 ([Softmax](../Softmax/Readme.md)). [Internals. The transformer forward pass](../Internals.%20The%20transformer%20forward%20pass/Readme.md) shows how the scores are computed.

So the model never “writes an answer.” It only answers one question, again and again: given the text so far, how good is each possible next token?

## 1. How does the model build a reply?

Why this matters: once you see the loop, streaming, reply length limits, and cut-off answers all have one explanation.

The **prompt** is the input the application supplies. Suppose it contains just “Name the capital of France.”

![inference-one-request.svg](images/inference-one-request.svg)

How to read the diagram: follow the top row from left to right. **Input** goes into **Model run**, which turns it into scores. **Select a token** picks one, and **Reply** collects the chosen tokens. The arrow under the boxes goes back to Model run: if the reply is not finished, the chosen token is added to the input and the model runs again. The three rows at the bottom show that loop for our example, one row per model run.

1. **Run 1.** The model processes the prompt and produces scores at the last prompt position. Suppose the rule chooses `Paris`.
2. **Run 2.** The sequence now ends with `Paris`. The model scores what could follow that longer sequence, and the rule chooses a period. The visible reply now reads “Paris.”
3. **Run 3.** The rule selects an **end marker**, a special token that tells the application to stop. The user sees “Paris.” The end marker stays out of the displayed text. Generation can also stop when it reaches a configured output length.

Here is the same loop as a toy Python program. The `model` function stands in for a forward pass, and the dictionary stands in for billions of weights.

```python
def model(tokens):
    # Toy "forward pass": scores for each candidate next token.
    # A real model reads all the tokens; this toy only looks at the last one.
    table = {
        " France.": {"Paris": 7.0, "Lyon": 2.0, "<end>": 0.5},
        "Paris":   {".": 6.0, " is": 3.0, "<end>": 1.0},
        ".":       {"<end>": 8.0, " It": 2.0},
    }
    return table[tokens[-1]]

tokens = ["Name", " the", " capital", " of", " France."]
reply = []
max_new_tokens = 20

while len(reply) < max_new_tokens:
    scores = model(tokens)                  # 1. one model run
    choice = max(scores, key=scores.get)    # 2. rule: take the highest score
    if choice == "<end>":                   # 3. end marker: stop, never shown
        break
    tokens.append(choice)                   # 4. feed the choice back in
    reply.append(choice)

print("".join(reply))   # Paris.
```

A toy that looks only at the last token is a [Markov table](../Markov%20table/Readme.md). A real model reads the whole sequence, which is why it can tell “capital of France” from “capital of Italy.”

Real systems have the same shape.

1. **Meta’s Llama 3 reference code** runs this loop. The rule is `argmax` (take the highest score) when temperature is 0, and random sampling from the probabilities otherwise. It stops when it reaches a stop token, `<|eot_id|>` (“end of turn”) or `<|end_of_text|>`, or when it has generated `max_gen_len` tokens.
2. **The Claude API** tells you which stop happened. The response field `stop_reason` is `"end_turn"` when the model chose to finish, and `"max_tokens"` when your `max_tokens` limit cut the reply off. A reply that ends mid-sentence with `"max_tokens"` is the symptom of a limit set too low.
3. **Streaming** in a chat window is this loop made visible. The server sends each new piece of text as soon as the rule picks it, instead of waiting for the end marker.

## 2. How does a follow-up question get its context?

Why this matters: a model seems to remember you, but it does not. Knowing where the memory really lives tells you why chats “forget” and why long chats get slower and more expensive.

Suppose you now ask, “Which river runs through that city?” The words “that city” make sense only if the model has access to the earlier exchange about Paris. The **context** is the information available to the model for this prediction. The application can include the previous question and answer alongside your new question.

The Claude Messages API documentation says it plainly: the API is stateless, so you send the full conversation history with each request. The follow-up request carries all three messages:

```python
messages = [
    {"role": "user", "content": "Name the capital of France."},
    {"role": "assistant", "content": "Paris."},
    {"role": "user", "content": "Which river runs through that city?"},
]
```

For a Java developer, this is a stateless REST endpoint with no `HttpSession`. The client keeps the conversation and sends all of it with every call. If the application sends only the last message, the model has no way to know which city you mean.

A chat application can also save a short note such as “The city we’re discussing is Paris” and bring it into a later request. Saving the note and making it available are two separate actions. Either way, the earlier reply changed the conversation while the model’s weights stayed fixed. For an example of how training changes a weight, see [Training. Training vs. Inference](../Training.%20Training%20vs.%20Inference/Readme.md).

## 3. Four ways to look at the same request

Why this matters: “inference” covers problems at very different sizes, from one token choice to a whole product. Each size has its own article and its own questions.

![inference-reading-path.svg](images/inference-reading-path.svg)

How to read the diagram: each row is one scope, from the smallest at the top to the largest at the bottom, and names the article that covers it. Read across a row: the middle column says what happens at that scope, and the right column says what an inference engineer asks about it. The list below applies each row to the conversation about Paris.

1. **One token.** Why did the rule choose `Paris`? The rule for choosing from the scores is called a **decoding strategy**. It can pick the highest-scoring token, as the toy program does, or sample from the probabilities. Compare the two in [Inference. From logits to text with decoding and sampling](../Inference.%20From%20logits%20to%20text%20with%20decoding%20and%20sampling/Readme.md).
2. **One reply.** How much work must the model repeat to choose the period after `Paris`? Processing the prompt is called **prefill**. During the **decoding phase**, the model processes each newly chosen token to score the next one. A **key–value (KV) cache** holds results for earlier tokens, so they are not recomputed. See what the model saves and reads in [Inference. Prefill and KV cache](../Inference.%20Prefill%20and%20KV%20cache/Readme.md).
3. **Many requests.** Suppose two questions begin with the same long travel guide. On a service that supports **prompt caching**, the second request can reuse work for the identical opening tokens if the results are still cached. The model still generates a reply to the second question. Follow a cache hit and a miss in [Inference. Prompt caching across requests](../Inference.%20Prompt%20caching%20across%20requests/Readme.md).
4. **The application.** How does “that city” acquire a meaning in the follow-up? The application chooses which messages, documents, or saved notes to include, as in §2. They share the available space with the generated reply. The **context window** is the limit on how many tokens fit. Trace a saved note into a later request in [Inference. In-context learning, context windows, and memory](../Inference.%20In-context%20learning%2C%20context%20windows%2C%20and%20memory/Readme.md).

## 4. What do inference engineers measure?

Why this matters: “the model is slow” is not one problem. Two different waits feel slow, and they have different causes.

**Inference engineering** is the work of serving a trained model quickly, reliably, and at an affordable cost. Imagine that you send a question and the reply appears a little at a time.

1. **Time to first token (TTFT)** measures the wait from sending the request until the first output token arrives. It includes time in a queue, processing the prompt (prefill), and the network. A longer prompt means a longer TTFT.
2. **Time between tokens**, also called **inter-token latency (ITL)**, measures the average gap between successive output tokens. Each gap is roughly one decoding step.

Together they give the total wait. If the first token arrives after 2 seconds, later tokens arrive every 50 milliseconds, and the reply has 200 tokens, the reply finishes after 2 + 199 × 0.05 ≈ 12 seconds. The user starts reading after 2 seconds, which is why streaming feels faster than waiting 12 seconds for the whole reply.

Engineers also measure **throughput**, how many tokens or requests the whole service finishes per second, and how often requests fail under load. A cache illustrates the trade-offs. Keeping earlier calculations in memory costs space, but it can save computing time. When many users send requests at once, engineers can also spread the work across more machines.

## Advanced: Timing a streamed reply

You can measure both waits yourself. This sketch streams a reply with the Anthropic Python SDK and records when each piece of text arrives. A streamed piece can hold more than one token, so the average gap uses the token count that the API reports at the end.

```python
import time
import anthropic

client = anthropic.Anthropic()   # reads the ANTHROPIC_API_KEY environment variable
start = time.perf_counter()
first = None

with client.messages.stream(
    model="claude-sonnet-5-5",
    max_tokens=300,
    messages=[{"role": "user", "content": "Describe Paris in five sentences."}],
) as stream:
    for text in stream.text_stream:
        if first is None:
            first = time.perf_counter() - start    # time to first token
    final = stream.get_final_message()

total = time.perf_counter() - start
tokens = final.usage.output_tokens
print(f"TTFT: {first:.2f} s")
print(f"ITL:  {(total - first) / (tokens - 1) * 1000:.0f} ms")   # average gap
print(f"stop: {final.stop_reason}")                 # end_turn or max_tokens
```

The ITL formula is the one NVIDIA’s benchmarking guide uses: the time after the first token, divided by the number of gaps.

Run it at a quiet time and at a busy time, and the numbers start to tell you what is happening on the server. A serving engine runs many conversations together in one **batch**, because one read of the weights can serve all of them ([Internals. The transformer forward pass](../Internals.%20The%20transformer%20forward%20pass/Readme.md#advanced-what-one-forward-pass-costs) explains why). NVIDIA’s guide describes the trade-off: as more requests run at once, the service’s total throughput rises until the GPU is saturated, but each user gets fewer tokens per second. Requests beyond the largest batch wait in a queue, and that wait shows up in TTFT.

| What you see | Likely cause | What to check first |
|---|---|---|
| Long TTFT, normal gaps | Queueing, or a long prompt to prefill | Queue time, prompt length, prompt caching |
| Normal TTFT, slow gaps | Large batches on a busy server | How many requests run at once |
| Reply cut off mid-sentence | The output limit was reached | `stop_reason == "max_tokens"`; raise `max_tokens` |

## Check your understanding

1. In one sentence, what does a model actually compute in one run?

   <details>
   <summary>Answer</summary>

   One score for every token in its vocabulary, saying how good each one is as the next token after the text so far.

   </details>

2. The rule has just chosen `Paris`. What does the model use to score the next token, and why does the period appear in the reply while the end marker does not?

   <details>
   <summary>Answer</summary>

   It uses the original prompt together with `Paris`. The period is an ordinary text token, so the application displays it. The end marker tells the application to stop.

   </details>

3. In the toy Python loop, what are the two ways the loop can end?

   <details>
   <summary>Answer</summary>

   The rule chooses `<end>`, or the reply reaches `max_new_tokens`. Llama 3’s code has the same two exits: a stop token or `max_gen_len`.

   </details>

4. A Claude API reply ends in the middle of a sentence. Which field tells you why, and what value would you expect?

   <details>
   <summary>Answer</summary>

   `stop_reason`, with the value `"max_tokens"`: the reply hit the `max_tokens` limit. A reply the model finished on its own has `"end_turn"`.

   </details>

5. Do the weights change while the model writes “Paris.”? Do they change after the conversation?

   <details>
   <summary>Answer</summary>

   No to both. Inference only reads the weights. Only training changes them.

   </details>

6. The application saved “The city we’re discussing is Paris.” Is saving the note enough for the model to know what “that city” means in a new request?

   <details>
   <summary>Answer</summary>

   No. The application must make the city available in the new context, for example by including the note or the earlier exchange. Answering the first question did not change the model’s weights.

   </details>

7. Your application sends the Claude API only the newest user message each time. What goes wrong in the Paris conversation, and why?

   <details>
   <summary>Answer</summary>

   The model cannot tell which city “that city” means. The Messages API is stateless, so the earlier question and answer must be sent again in `messages` with every request.

   </details>

8. Two questions start with the same long travel guide but end differently. What can the service reuse across those requests? What can it reuse as it generates one reply?

   <details>
   <summary>Answer</summary>

   Across requests, a prompt cache can reuse calculations for the matching opening tokens. The model still processes the new question and generates its own reply. Within that reply, a KV cache lets each new token use results already computed for earlier tokens.

   </details>

9. The first token arrives after 1 second, later tokens arrive every 40 milliseconds, and the reply has 101 tokens. When does the reply finish?

   <details>
   <summary>Answer</summary>

   After 1 + 100 × 0.04 = 5 seconds. There are 100 gaps after the first token.

   </details>

10. At busy times, users wait longer for the first token, but later tokens arrive at their usual pace. Which timing changed, and what would you check first?

    <details>
    <summary>Answer</summary>

    Time to first token increased. Check how long requests wait in the queue and how long their prompts take to process. The gaps between later tokens stayed the same.

    </details>

11. A provider runs more conversations in each batch. What happens to the service’s total throughput and to the speed one user sees?

    <details>
    <summary>Answer</summary>

    Total throughput rises, until the GPU is saturated, because one read of the weights serves more conversations. Each user gets fewer tokens per second, so the gaps between tokens grow.

    </details>

# Sources

- [Meta — The Llama 3 generation loop, next-token selection, and stopping conditions](https://github.com/meta-llama/llama3/blob/main/llama/generation.py#L160-L205)
- [Meta — Llama 3 stop tokens](https://github.com/meta-llama/llama3/blob/main/llama/tokenizer.py)
- [Anthropic — Working with the Messages API (stateless requests, stop reasons)](https://platform.claude.com/docs/en/build-with-claude/working-with-messages)
- [Anthropic — Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming)
- [Hugging Face — How chat messages become model input](https://huggingface.co/docs/transformers/en/chat_templating)
- [LangChain — Storing and recalling information across conversations](https://docs.langchain.com/oss/python/langchain/long-term-memory)
- [Hugging Face — How the key–value cache works](https://huggingface.co/docs/transformers/en/cache_explanation)
- [vLLM — Reusing a prompt prefix across requests](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/)
- [NVIDIA — Context length, time to first token, and other inference measurements](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts/)
- [Baseten — Inference engineering, from a single model to a service](https://www.baseten.co/inference-engineering/book/00-inference/)
