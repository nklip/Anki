# Inference. Decoding

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**During decoding, a language model takes the most recently chosen token as input and scores the possible next tokens.** A **token** can be a word, part of a word or a special marker.

You type `The cat sat`. The first word of the reply, `on`, has already appeared. What happens while you wait for `the` and `mat`? Follow one reply, counting each word as one token.

1. [Where does decoding begin?](#1-where-does-decoding-begin)
2. [What happens in one decode step?](#2-what-happens-in-one-decode-step)
3. [Why must the next step wait?](#3-why-must-the-next-step-wait)
4. [How can two replies advance together?](#4-how-can-two-replies-advance-together)
5. [How many decode steps does a reply need?](#5-how-many-decode-steps-does-a-reply-need)
6. [What sets the pace of a streamed reply?](#6-what-sets-the-pace-of-a-streamed-reply)

## 1. Where does decoding begin?

Your input is called the **prompt**. During [prefill](../Inference.%20Prefill/Readme.md), the model processes `The cat sat`. The scores at `sat` let the app choose `on`. Follow the blue return arrow from “Select a token” to “Decode” to see how the reply continues.

![where-this-fits.svg](images/where-this-fits.svg)

The **decoding phase** begins when the model processes `on`. Each trip around the loop is one **decode step**. A [decoding strategy](../Inference.%20Decoding%20strategies%20and%20sampling/Readme.md) is the rule for choosing a token from scores. The same rule can choose `on` after prefill and `the` after the first decode step.

## 2. What happens in one decode step?

Our model is a **decoder-only transformer**. It processes tokens through a stack of layers. **Attention** lets a token use information from earlier positions. Each attention layer saves two lists of numbers per position, a key and a value, in the [key–value (KV) cache](../Inference.%20KV%20cache/Readme.md). Find the three saved positions in blue and the new input in green.

![one-decode-step.svg](images/one-decode-step.svg)

Only `on` goes through the layers this time. Each layer adds its key and value for `on`. With **full attention**, the new position can use information from all four positions, including itself.

The model produces raw scores, called **logits**, for the possible next tokens. Here **greedy decoding** picks the highest score, so `the` wins with `2.8`. **You can already see `on the`. The cache still ends at `on`.** Processing `the` will add the fifth entry.

## 3. Why must the next step wait?

The model knows the whole prompt up front, so each layer can process its positions in parallel. During generation, the next input depends on a choice. Suppose we override the greedy choice and pick `my`. Compare the scores for `mat` and `lap` in the two cases.

![two-continuations.svg](images/two-continuations.svg)

The scores after `on` are for the very next token. Processing `the` gives `mat` the higher score. Processing `my` gives `lap` the higher score. The model builds the reply by using its own earlier choices as input. This is called **autoregressive generation**.

In **speculative decoding**, a helper can propose several tokens for the main model to check together. Here we use the ordinary loop that chooses one token at a time.

## 4. How can two replies advance together?

A server can group independent requests into a **batch**. Suppose prefill has led to `on` for one request and `across` for another. The server can process both tokens at once. Read across each row to follow one reply and down each column to see one batch.

![two-replies.svg](images/two-replies.svg)

In the second step, both requests feed in `the`. One uses the cache for `The cat sat on`, the other for `The boat sailed across`. The same input token can lead to `mat` in one reply and `lake` in the other. Neither request needs the other’s result.

## 5. How many decode steps does a reply need?

Suppose the app checks whether to stop after every choice. Read down to the third word, then compare what happens to `mat` under the two stopping rules.

![two-stopping-rules.svg](images/two-stopping-rules.svg)

- **Limit of three new tokens.** The app stops as soon as it chooses `mat`. Prefill supplied the first choice. Two decode steps processed `on` and `the`.
- **Wait for an end marker.** The model processes `mat` and the next choice is a special **end-of-sequence (EOS) token**. The app hides that marker and stops. This took three decode steps.

For this loop, **count every chosen token, including any end marker, then subtract one**. If the limit is one new token, prefill alone supplies the scores for it.

## 6. What sets the pace of a streamed reply?

With **streaming**, the app receives parts of the answer as it is written. Here each token arrives separately, and the app stops at three. Read the times in milliseconds (ms), then count the gaps.

![token-gaps.svg](images/token-gaps.svg)

The **time to first token** is 500 ms from sending the request to receiving `on`. The average gap between arrivals, or **inter-token latency**, is `(620 − 500) ÷ 2 = 60 ms`. At that pace, ten more tokens would add 600 ms to the wait.

With full attention, each step has more saved positions to read as the reply grows. The gaps can get longer. A server can also send several tokens together, so a pause on screen can cover several steps.

## Check your understanding

The prompt is `Birds fly south`. The app uses greedy decoding and stops after two new tokens. Use the scores and arrival times below.

![decoding-practice.svg](images/decoding-practice.svg)

1. Which token does the model process in its first decode step? Where did the scores for choosing it come from?

   <details>
   <summary>Answer</summary>

   It processes `in`. Prefill produced the scores at `south`, and the rule chose `in` because 1.6 beats 0.9.

   </details>

2. Which token wins the second choice? Where does the cache end when the app stops?

   <details>
   <summary>Answer</summary>

   `winter` wins with 2.3. The cache covers `Birds fly south in`. The app stops before feeding `winter` back in.

   </details>

3. If the first choice had been `each`, could you use the scores after `in` to choose the second token?

   <details>
   <summary>Answer</summary>

   No. The model would need to process `each` to score continuations of `Birds fly south each`.

   </details>

4. Another request has also just chosen `in`. Can the server process both together? Must both choose `winter` next?

   <details>
   <summary>Answer</summary>

   The server can batch them. Each uses its own earlier context, so the scores and choices can differ.

   </details>

5. How many decode steps did the reply take? What if the app had continued and chosen an end marker right after `winter`?

   <details>
   <summary>Answer</summary>

   One step processed `in`. Choosing the end marker would take a second step to process `winter`.

   </details>

6. How long did the first token take to arrive? How much longer did you wait for the second?

   <details>
   <summary>Answer</summary>

   The first wait was 320 ms. The only gap was `400 − 320 = 80 ms`.

   </details>

# Sources

- [NVIDIA, Prefill, decoding and batching](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/)
- [Hugging Face, Tokenization algorithms](https://huggingface.co/docs/transformers/en/tokenizer_summary)
- [Hugging Face, Attention and the cached generation loop](https://huggingface.co/docs/transformers/en/cache_explanation)
- [Hugging Face, Next-token scores in model outputs](https://huggingface.co/docs/transformers/en/main_classes/output)
- [Hugging Face, Greedy decoding and sampling](https://huggingface.co/docs/transformers/en/generation_strategies)
- [Hugging Face, Assisted and speculative decoding](https://huggingface.co/docs/transformers/en/assisted_decoding)
- [Hugging Face, How requests share a batch](https://huggingface.co/docs/transformers/en/continuous_batching_architecture)
- [Hugging Face, Generation limits and end tokens](https://huggingface.co/docs/transformers/en/main_classes/text_generation)
- [Hugging Face, Removing special tokens from displayed text](https://huggingface.co/docs/transformers/en/main_classes/tokenizer)
- [NVIDIA, Streaming and inter-token latency](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts/)
- [vLLM, Reusing a matching prompt prefix](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/)
