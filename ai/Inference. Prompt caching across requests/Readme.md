# Inference. Prompt caching across requests

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**A prompt cache, also called a prefix cache, lets a model reuse work when a new prompt starts the same way as an earlier one.** The model still processes the new question and generates an answer for it.

Imagine a museum app that sends the same visitor guide with every question. One visitor asks, “When does the museum open?” Another asks, “Where are the lockers?” Follow the guide from the app to the model server to see what the second request can reuse. Then follow one visitor through three turns to see when earlier messages earn a cache discount.

**Why this matters:** most apps resend the same long beginning on every call: instructions, tool definitions, a document, the chat so far. Caching that beginning makes repeat calls faster and much cheaper. On Claude, reading cached input costs a tenth of the normal input price or less.

**The eight questions:**

1. [What work can two requests share?](#1-what-work-can-two-requests-share)
2. [What happens on a cache hit or miss?](#2-what-happens-on-a-cache-hit-or-miss)
3. [What do the three caches store?](#3-what-do-the-three-caches-store)
4. [Why does the order of the prompt matter?](#4-why-does-the-order-of-the-prompt-matter)
5. [How much of a match can the system reuse?](#5-how-much-of-a-match-can-the-system-reuse)
6. [Why can a matching prompt miss later?](#6-why-can-a-matching-prompt-miss-later)
7. [How do you measure what caching saved?](#7-how-do-you-measure-what-caching-saved)
8. [How many tokens do earlier chat messages cost?](#8-how-many-tokens-do-earlier-chat-messages-cost)

## 1. What work can two requests share?

A **prompt** is the input the app sends to the model. Here it contains an instruction (“Answer using the visitor guide”), the guide itself, and one visitor’s question. The model processes this input in small units called **tokens**. A token can represent a word, part of a word, or punctuation.

Before it can answer, the model processes the input tokens. This stage is called **prefill**. A **cache** keeps results of earlier work so the system can use them again. On the map, find “Check prefix cache” between “Assemble context” and “Model execution.” This is where the system can find work already done on the instruction and guide.

![where-this-fits.svg](images/where-this-fits.svg)

The question about lockers still needs processing. Once the input is ready, the model writes the answer one token at a time. Follow one reply from its first token to its last in [Inference. Prefill and KV cache](../Inference.%20Prefill%20and%20KV%20cache/Readme.md).

### Where does the prefix cache live?

The **prefix** is the tokens at the start of a prompt. As the model processes them, it computes **keys and values (KV)** that later tokens read through **attention**. In the diagram, the app keeps the chat history and chooses what to send. The museum’s vLLM server keeps reusable keys and values in its graphics processing unit (GPU) memory and uses an index to find the blocks for a matching start.

![prefix-cache-location.svg](images/prefix-cache-location.svg)

## 2. What happens on a cache hit or miss?

The **suffix** is everything after the shared prefix. In the diagram, the instruction and guide form the shared prefix. The opening-time and lockers questions are two different suffixes.

![shared-prefix-reuse.svg](images/shared-prefix-reuse.svg)

### How does the first request leave work for the second?

Read the sequence diagram from top to bottom; the two right-hand columns are the same server. Follow the first lookup to the cache write, then the second lookup to the reuse.

![prefix-cache-sequence.svg](images/prefix-cache-sequence.svg)

The **write** keeps eligible blocks that the model computed during prefill. They can remain available after the server sends the opening-time reply. On a **read**, the second request matches those blocks and the model uses their keys and values to process the lockers question. If the server has already removed the blocks to make room, the request still contains the guide, so the model can process it again.

## 3. What do the three caches store?

**In the museum’s single-GPU vLLM server, the per-request KV cache and the prompt cache (prefix cache) can use the same physical block of GPU memory.** In the diagram, block 7 holds keys and values for part of the guide. The first request uses it while generating its reply. A later request with a matching prefix finds the same block through the prefix index.

Follow the words **“We open at 10 a.m.”** through the diagram. If the cached prefix covers that earlier reply, the model reuses its keys and values **as context** for “And when do you close?” and still generates a new answer. If another visitor sends the identical opening-time request, the gateway’s **response cache** can return “We open at 10 a.m.” **as the answer itself**, without calling the model.

![cache-types.svg](images/cache-types.svg)

| Cache | What it saves | Lifetime | Charges on a hit |
| --- | --- | --- | --- |
| Per-request KV cache | Keys and values for this call’s prompt and reply so far | One call | Usual input and output |
| Prompt cache (prefix cache) | Keys and values for a matching prompt prefix | Across calls, until eviction or a time limit | Discounted input for the matched prefix; the new reply is ordinary output |
| Response cache | A complete answer | A **time to live (TTL)** the app sets, such as one hour | No model tokens, because the model is not called |

When a request ends, it releases its reference to block 7. With prefix caching on, the idle block stays in the index and can serve later matches until vLLM evicts it to reuse the space. A prompt-cache hit still runs generation, so two identical questions can get different answers. None of the three caches changes the model’s learned parameters, or **weights**.

## 4. Why does the order of the prompt matter?

A prefix matches when its tokens are identical, in order, from the start. Each token’s keys and values can depend on the tokens before it. A small change near the beginning can therefore affect the saved work for an entire guide that follows. Even a rewrite with the same meaning can change the tokens.

![stable-prefix-layout.svg](images/stable-prefix-layout.svg)

Compare the two layouts. If a changing timestamp comes before the guide, the match stops at the first differing token in the time. The system cannot skip over that difference and resume using the old guide’s keys and values. Put the fixed instruction and guide first, then add the timestamp and question. That order gives both requests a long identical beginning. Keep other shared input, such as tool descriptions and images, consistent too, and use the same model.

## 5. How much of a match can the system reuse?

A system may save work only at particular stopping points. For example, vLLM can group tokens into fixed-size **blocks** and reuse complete matching blocks. In this small example, each letter stands for one token and each block holds four.

![reuse-boundary.svg](images/reuse-boundary.svg)

Read each row from the left. Both start with `A B C D` and `E F G H`. In the third block, `I J K L` becomes `I J x y`. **Ten tokens match, but only eight fill complete matching blocks.** The model processes the third block again, including `I` and `J`. Four is the block size for this example. A hosted service can use other rules, such as a minimum prefix length and eligible message endings.

## 6. Why can a matching prompt miss later?

Saved work takes space. **Expiration** means an entry reaches its time limit. **Eviction** means the system removes an entry, for example to make room for another one. Follow the two paths in the diagram. Either can leave the model with work to repeat when the next museum visitor asks a question.

![cache-lifetime.svg](images/cache-lifetime.svg)

Location matters too: a request routed to a different serving machine may miss. Each service also decides which prefixes qualify and for how long.

- **OpenAI.** For GPT-5.6 and later, prefixes of at least 1,024 input tokens are cached automatically. The default minimum lifetime for cached-read pricing is 30 minutes, and the Responses API also offers 12 hours.
- **Claude.** The app asks for caching with `cache_control`. The default lifetime is five minutes, with a one-hour option (`"ttl": "1h"`) at a higher write price. On Claude Sonnet 5.5 and Opus 5.5 a prefix needs at least 512 tokens; a shorter one is processed normally, without an error.

In Python, the museum app marks the end of the guide as its cache point:

```python
import anthropic

guide_text = open("visitor_guide.txt").read()
client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=500,
    system=[{"type": "text", "text": "Answer using the visitor guide."},
            {"type": "text", "text": guide_text,
             "cache_control": {"type": "ephemeral"}}],
    messages=[{"role": "user", "content": "Where are the lockers?"}],
)
u = response.usage
print(u.cache_creation_input_tokens, u.cache_read_input_tokens, u.input_tokens)
```

The first call reports the guide as a cache write. A call with the same beginning within five minutes reports it as a cache read.

## 7. How do you measure what caching saved?

Start with the three measurements in the diagram. Each answers a different question about the visitors’ wait or the app’s bill.

![cache-measurements.svg](images/cache-measurements.svg)

1. **How much input was reported as cached?** Of 1,280 input tokens, 1,024 were cached and 256 were uncached. The cached share is 1,024 ÷ 1,280 = **80%**. All 1,280 still occupy space in the model’s **context window**, the token capacity of the request.

   - In the **OpenAI Responses API**, divide `usage.input_tokens_details.cached_tokens` by `usage.input_tokens`, which counts all input tokens.
   - In the **Claude Messages API**, `usage` reports cache reads (`cache_read_input_tokens`), cache writes (`cache_creation_input_tokens`), and other input (`input_tokens`) separately. Divide reads by the sum of all three. Both cache counts at zero means nothing was read or written, for example because the prefix was below the minimum.

2. **How much sooner did the visitor get an answer?** In the example, prefill falls from 6 seconds to 2. Generating the reply takes 4 seconds both times. Total server time falls from 10 seconds to 6, a **40% reduction**. **Time to first token**, the wait the visitor feels, also includes queue and network time.
3. **How much did the request cost?** Multiply the token counts for cache reads, new cache writes, ordinary input, and generated output by their respective prices, then add the charges.

## 8. How many tokens do earlier chat messages cost?

**Earlier user messages and assistant replies count as input on every turn that includes them.** A reply counts as output when the model writes it, then as input each time the app resends it. Those tokens earn the discounted read rate only on a turn whose cached prefix already covers them.

Suppose the **same visitor** asks when the museum opens, where the lockers are, and whether they’re free. The app resends the instruction, the guide, and the conversation so far on every call, and moves its cache point forward each turn. The chat bubbles show excerpts, and the counts use full messages without formatting overhead.

![museum-chat-token-cost.svg](images/museum-chat-token-cost.svg)

1. **Turn 1 saves the guide.** The 1,024-token instruction and guide are written to the cache. The 64-token question is ordinary input, and the answer is 128 output tokens.
2. **Turn 2 saves the first exchange.** The guide is a 1,024-token cache read. The first question and answer (64 + 128 = **192 tokens**) are written to extend the cached prefix. The new lockers question is 64 ordinary tokens, and its reply is 96 output tokens.
3. **Turn 3 reads the longer prefix.** All **1,216 tokens**, the guide plus the first exchange, are cache reads. The lockers exchange and the new question about fees (64 + 96 + 64 = **224 tokens**) are ordinary input. The reply is 48 output tokens.

### How many tokens does the cache save?

Each input token falls in one column per request; output is charged separately.

| Request | Discounted read | New cache write | Ordinary input | Total input | Generated output |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 · Opening time | 0 | 1,024 | 64 | **1,088** | 128 |
| 2 · Locker location | 1,024 | 192 | 64 | **1,280** | 96 |
| 3 · Locker fees | 1,216 | 0 | 224 | **1,440** | 48 |

The hits skip prefill for **1,024 of 1,280 input tokens (80%)** on turn 2 and **1,216 of 1,440 (about 84%)** on turn 3. They free **0 tokens in the context window** because the cached prefix is still part of each prompt. Across the three calls, the API counts 3,808 input tokens. Had the app kept its cache point at the end of the guide, the first exchange would cost the ordinary rate on every later turn.

Sending a short summary in place of older messages is the other way to cut input. For how an app chooses which history to include, see [Inference. In-context learning, context windows, and memory](../Inference.%20In-context%20learning%2C%20context%20windows%2C%20and%20memory/Readme.md).

## Check your understanding

1. The first visitor asked about opening time. The second asks about lockers. If the system saved the work on the instruction and guide, what can the model reuse, and what work does it still do?

   <details>
   <summary>Answer</summary>

   It can reuse the prefill work on the shared instruction and guide. It still processes the lockers question and generates a reply to that visitor.

   </details>

2. The app returns a saved opening-time reply without asking the model to generate any tokens. Which cache made that possible?

   <details>
   <summary>Answer</summary>

   A response cache. It stores the finished reply. A prompt cache would save work on the input, and the model would still need to generate the reply.

   </details>

3. The app must send a changing timestamp with every question. Where should it put the timestamp so the guide can be reused, and why?

   <details>
   <summary>Answer</summary>

   Put the timestamp after the fixed instruction and guide. If the time changes before the guide, the matching prefix ends at the first changed token, even when the guide has exactly the same wording.

   </details>

4. A cache holds three blocks of four tokens each. A new prompt matches the first eleven tokens, but the twelfth changes. How many tokens can the model skip processing?

   <details>
   <summary>Answer</summary>

   Eight tokens. The first two blocks match in full. The changed twelfth token makes the third block ineligible, so the model processes all four tokens in that block again.

   </details>

5. The museum sends exactly the same prompt later that afternoon. What two things could have happened to the saved work in the meantime?

   <details>
   <summary>Answer</summary>

   The entry could have expired when its time limit ended, or the system could have evicted it to make space. In either case, the model may need to process the input again.

   </details>

6. A request reports 80% cached input. Its server time falls from 10 seconds to 6. Did it use 80% less server time? How much did it save?

   <details>
   <summary>Answer</summary>

   No. It saved 4 of the original 10 seconds, or 40%. The 80% counts input tokens. The server still spent time processing the remaining input and generating the answer.

   </details>

7. Suppose the museum app stops every cache write at the end of the guide. On turn 3 it includes the same first question and answer. Do those 192 tokens earn a cache read? What would let them earn one?

   <details>
   <summary>Answer</summary>

   They cost the ordinary input rate. To get the discount on turn 3, the app could extend the cache through the first answer on turn 2. Turn 3 could then read the matching 1,216-token prefix while the entry is still available.

   </details>

8. The Python call in section 6 reports the guide as a cache write. An identical call arrives 10 minutes later. What does `usage` most likely show, and which setting would change that?

   <details>
   <summary>Answer</summary>

   Another cache write, not a read: the default five-minute lifetime has passed. Setting `"ttl": "1h"` in `cache_control` keeps the entry for an hour at a higher write price.

   </details>

# Sources

- [OpenAI guide to prompt caching, eligible prefixes, pricing, and retention](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Claude guide to prompt caching, minimum lengths, lifetimes, prices, and the Python SDK](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [vLLM guide to automatic prefix caching and its performance limits](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/)
- [vLLM design for caching and evicting prefix blocks](https://docs.vllm.ai/en/stable/design/prefix_caching/)
- [Hugging Face Transformers guide to the KV cache during generation](https://huggingface.co/docs/transformers/main/cache_explanation)
- [vLLM guide to GPU memory for the KV cache](https://docs.vllm.ai/en/stable/configuration/optimization/#gpu-memory-utilization)
- [Cloudflare guide to caching complete model responses](https://developers.cloudflare.com/ai-gateway/features/caching/)
- [NVIDIA guide to measuring inference latency and time to first token](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts/)
