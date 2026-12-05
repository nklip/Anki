# Inference. Prompt caching across requests

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**A prompt cache, also called a prefix cache, lets a model reuse work when a new prompt starts the same way as an earlier one.** The model still processes the new question and generates an answer for it.

Imagine a museum app that sends the same visitor guide with every question. One visitor asks, “When does the museum open?” Another asks, “Where are the lockers?” Follow the guide from the app to the model server to see what the second request can reuse. Then follow one visitor through three turns to see when earlier messages earn a cache discount.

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

The **prefix** is the sequence of tokens at the beginning of a prompt. As the model processes those tokens, it computes numbers called **keys and values (KV)**. Later tokens use those numbers to draw on earlier ones through a calculation called **attention**.

In the diagram, the museum runs the model on one server using vLLM. The app keeps the chat history and chooses which messages to send. The server keeps reusable keys and values in the memory of its graphics processing unit (GPU). When the start of a prompt matches, the server uses an index to find the blocks holding those keys and values.

![prefix-cache-location.svg](images/prefix-cache-location.svg)

## 2. What happens on a cache hit or miss?

The **suffix** is everything after the shared prefix. In the diagram, the instruction and guide form the shared prefix. The opening-time and lockers questions are two different suffixes.

![shared-prefix-reuse.svg](images/shared-prefix-reuse.svg)

### How does the first request leave work for the second?

Read the sequence diagram from top to bottom. The two columns on the right belong to the same model server. Follow the first lookup down to the cache write, then follow the second lookup to see what the model can reuse.

![prefix-cache-sequence.svg](images/prefix-cache-sequence.svg)

The **write** keeps eligible blocks that the model computed during prefill. They can remain available after the server sends the opening-time reply. On a **read**, the second request matches those blocks and the model uses their keys and values to process the lockers question. If the server has already removed the blocks to make room, the request still contains the guide, so the model can process it again.

## 3. What do the three caches store?

**In the museum’s single-GPU vLLM server, the per-request KV cache and the prompt cache (prefix cache) can use the same physical block of GPU memory.** In the diagram, block 7 holds keys and values for part of the guide. The first request uses that block while generating its reply. A later request with a matching prefix can find the same block through the prefix index.

Follow the words **“We open at 10 a.m.”** through the diagram. If the cached prefix covers that earlier reply, the model can reuse its keys and values **as context** for “And when do you close?” and generate a new answer. If another visitor sends the identical opening-time request, the gateway’s response cache can return “We open at 10 a.m.” **as the answer itself**.

![cache-types.svg](images/cache-types.svg)

A **request** here is one call to the model. Its **prompt** is the input to that call, including any guide or chat history the app sends. As the model writes its reply, the per-request KV cache holds keys and values for the prompt tokens and the reply tokens processed so far. The next visitor question starts a new call. That call can reuse a matching prefix from an earlier call through the prompt cache.

| Cache | What it saves | Where it lives | When it helps | Lifetime / time to live (TTL) | Model-provider token charges on a hit |
| --- | --- | --- | --- | --- | --- |
| Per-request KV cache | Keys and values for this call’s prompt and reply so far | GPU memory on the vLLM server | Each new reply token uses earlier tokens’ keys and values. | One call. When it ends, it releases its references to the blocks. | Usual input and output charges. Reusing a block within the call adds no charge or discount. |
| Prompt cache (prefix cache) | Keys and values for a matching prompt prefix | The server’s prefix index points to existing GPU blocks. | A follow-up can reuse the earlier answer as context for a new reply. | Across calls. In local vLLM an idle entry can serve hits until eviction. A hosted service can also set a TTL. | Discounted input rate for the matched prefix. Other input gets the ordinary or applicable cache-write rate. The fresh reply gets the output rate. |
| Response cache | A complete answer | The museum’s API gateway, or the app itself in another setup | An identical opening-time request can get the saved reply directly. | The app sets the TTL. Here the reply is valid for one hour, from 09:00 until 10:00. | **0 input tokens and 0 output tokens** for this hit. The gateway answers without calling the model. |

Even if two visitors ask exactly the same question, a prompt-cache hit still runs generation, so their answers can differ. All three caches leave the model’s learned parameters, or **weights**, unchanged.

### What happens to block 7 when a request ends?

The finished request **releases its reference** to block 7. If another active request is reading that block, it keeps its own reference and continues using it. Once the last request releases its reference, vLLM can reclaim the space.

With prefix caching enabled, that idle block can stay in the index. A matching request can use it again until vLLM evicts the entry to reuse the space. With prefix caching off, the next request computes the guide’s keys and values again. This example keeps KV data on the GPU. vLLM can also be configured to move it to CPU memory.

### How long can the app reuse a finished answer?

The app can set a **time to live (TTL)** for a response cache entry. With response caching enabled on Cloudflare AI Gateway, for example, the app can send the header `cf-aig-cache-ttl: 3600` to choose one hour. The gateway supports TTLs from 60 seconds to one month.

Suppose the app saves “We open at 10 a.m.” at 09:00. At 09:30 the gateway can serve that answer for an identical request without calling the model. The entry expires at 10:00. If the next identical request arrives at 10:05, the gateway asks the model for a fresh answer. This timer applies to the saved reply independently of whether vLLM still has block 7.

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

Location matters too. OpenAI keeps cached state on individual serving machines. If the next request goes to a different machine, that machine needs its own copy of the matching state to skip the computation. Each service also decides which prefixes qualify for a cached read and how long they stay eligible.

- **OpenAI.** For GPT-5.6 and later, a prefix needs at least 1,024 visible input tokens. The service can choose eligible stopping points automatically, or the app can mark one explicitly. The default minimum lifetime for cached-read pricing is 30 minutes. The Responses API also offers 12 hours. A qualifying request can receive the cached-read price even if the service has to recompute the prefix.
- **Claude.** On the Messages API, the app enables caching with `cache_control`. If the prefix is shorter than the model’s minimum, Claude processes it normally and skips caching without raising an error. The default lifetime is five minutes, with a one-hour option at a higher cache-write price.

## 7. How do you measure what caching saved?

Start with the three measurements in the diagram. Each answers a different question about the visitors’ wait or the app’s bill.

![cache-measurements.svg](images/cache-measurements.svg)

1. **How much input was reported as cached?** Of 1,280 input tokens, 1,024 were cached and 256 were uncached. The cached share is 1,024 ÷ 1,280 = **80%**. All 1,280 still occupy space in the model’s **context window**, the token capacity of the request.

   - In the **OpenAI Responses API**, divide `usage.input_tokens_details.cached_tokens` by `usage.input_tokens`, which counts all input tokens.
   - In the **Claude Messages API**, the `usage` object counts cache reads (`cache_read_input_tokens`), new cache writes (`cache_creation_input_tokens`), and remaining input (`input_tokens`) separately. Divide the read count by the sum of all three. If both cache counts are zero, the request neither read nor wrote a cache entry. A prefix below the model’s minimum is one possible reason.

2. **How much sooner did the visitor get an answer?** In the example, prefill falls from 6 seconds to 2. Generating the reply takes 4 seconds both times. Total server time falls from 10 seconds to 6, a **40% reduction**. To measure when the visitor *starts* seeing a reply, track **time to first token** from sending the request to receiving the first output token. That wait also includes time spent in the queue and on the network.
3. **How much did the request cost?** Multiply the token counts for cache reads, new cache writes, ordinary input, and generated output by their respective prices, then add the charges. When prices are quoted per million tokens, divide each token count by one million before multiplying.

## 8. How many tokens do earlier chat messages cost?

**Earlier user messages and assistant replies count as input on every turn that includes them.** A reply counts as output when the model writes it. If the app keeps that reply in five later prompts, its tokens count as input five times. Those tokens earn the discounted read rate on a turn that matches a previously cached prefix covering the reply.

Suppose the **same visitor** asks when the museum opens, where the lockers are, and whether they’re free. The app sends the instruction, the guide, and the conversation so far on every call.

**All three turns in this example use the same prompt cache (prefix cache).** The saved prefix starts at the first token of the prompt. On turn 1 it ends after the guide (1,024 tokens). On turn 2 it grows to include the first question and answer (1,216 tokens). On turn 3 the service reads that longer prefix at the discounted rate. The chat bubbles show excerpts, and the counts use full messages without formatting overhead.

![museum-chat-token-cost.svg](images/museum-chat-token-cost.svg)

**Turn 1 saves the guide.** The cache write ends after the 1,024-token instruction and guide. The visitor’s 64-token question comes after that point, so it costs the ordinary input rate. The model then generates a 128-token answer. If the app had also cached through the question, those 64 tokens could already earn the discount on turn 2.

**Turn 2 saves the first exchange.** The guide earns a discounted read for 1,024 tokens. The first question is already in the chat but was outside the saved prefix. The first answer was output on turn 1 and appears as input for the first time now. The app extends the cached prefix through that answer. The service charges **192 tokens at the cache-write rate** (64 for the question + 128 for the answer). The new lockers question costs 64 ordinary input tokens, and its reply costs 96 output tokens.

**Turn 3 gets the discount on the first exchange.** The request starts with the same guide, first question, and first answer. The entry from turn 2 is still available, so **all 1,216 tokens get the cache-read rate**, including those **192 history tokens**. The previous lockers question (64), its answer (96), and the new question about fees (64) fall after the saved prefix. They add up to **224 ordinary input tokens**. The model generates a new 48-token reply.

### How many tokens does the cache save?

In this example the service prices cache reads, new cache writes, and ordinary input separately. Each input token goes into one column per request. Output is charged separately.

| Request | Discounted read | New cache write | Ordinary input | Total input | Generated output |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 · Opening time | 0 | 1,024 | 64 | **1,088** | 128 |
| 2 · Locker location | 1,024 | 192 | 64 | **1,280** | 96 |
| 3 · Locker fees | 1,216 | 0 | 224 | **1,440** | 48 |

The hits skip prefill for **1,024 of 1,280 input tokens (80%)** on turn 2 and **1,216 of 1,440 (about 84%)** on turn 3. They free **0 tokens in the context window** because the cached prefix still forms part of each prompt. Across the three calls, the API counts 3,808 input tokens.

What if the app kept caching **only the guide**? On turn 2 it would pay the discounted rate for 1,024 tokens and the ordinary rate for 256, with no new cache write. At a cache-read price of one tenth of the ordinary input price, that would save 72% of that turn’s input charge. On turn 3, the first question and answer would still cost the ordinary rate because the saved prefix would still end before them.

In the OpenAI Responses API, passing `previous_response_id` lets the service supply the earlier turns. Their input tokens still count when the service carries them forward. To count the input before generation, send the same request to `POST /v1/responses/input_tokens`. The count includes formatting for message roles and boundaries. After generation, the response’s usage shows how many tokens received the cache-read price.

If the app sends a short summary in place of older messages, the summary’s tokens are what enter that request. For how an app chooses which history to include, see [Inference. In-context learning, context windows, and memory](../Inference.%20In-context%20learning%2C%20context%20windows%2C%20and%20memory/Readme.md).

## Check your understanding

1. The first visitor asked about opening time. The second asks about lockers. If the system saved the work on the instruction and guide, what can the model reuse, and what work does it still do?

   <details>
   <summary>Answer</summary>

   It can reuse the prefill work on the shared instruction and guide. It still processes the lockers question and generates a reply to that visitor.

   </details>

2. The model server evicts the saved guide before the lockers question arrives. Where does the next request get the guide, and what work must the model repeat?

   <details>
   <summary>Answer</summary>

   The app includes the guide in the prompt. On a miss, the model computes the guide’s keys and values again during prefill before generating the reply.

   </details>

3. The app returns a saved opening-time reply without asking the model to generate any tokens. Which cache made that possible?

   <details>
   <summary>Answer</summary>

   A response cache. It stores the finished reply. A prompt cache would save work on the input, and the model would still need to generate the reply.

   </details>

4. The app must send a changing timestamp with every question. Where should it put the timestamp so the guide can be reused, and why?

   <details>
   <summary>Answer</summary>

   Put the timestamp after the fixed instruction and guide. If the time changes before the guide, the matching prefix ends at the first changed token, even when the guide has exactly the same wording.

   </details>

5. A cache holds three blocks of four tokens each. A new prompt matches the first eleven tokens, but the twelfth changes. How many tokens can the model skip processing?

   <details>
   <summary>Answer</summary>

   Eight tokens. The first two blocks match in full. The changed twelfth token makes the third block ineligible, so the model processes all four tokens in that block again.

   </details>

6. The museum sends exactly the same prompt later that afternoon. What two things could have happened to the saved work in the meantime?

   <details>
   <summary>Answer</summary>

   The entry could have expired when its time limit ended, or the system could have evicted it to make space. In either case, the model may need to process the input again.

   </details>

7. A request reports 80% cached input. Its server time falls from 10 seconds to 6. Did it use 80% less server time? How much did it save?

   <details>
   <summary>Answer</summary>

   No. It saved 4 of the original 10 seconds, or 40%. The 80% counts input tokens. The server still spent time processing the remaining input and generating the answer.

   </details>

8. Suppose the museum app stops every cache write at the end of the guide. On turn 3 it includes the same first question and answer. Do those 192 tokens earn a cache read? What would let them earn one?

   <details>
   <summary>Answer</summary>

   They cost the ordinary input rate. To get the discount on turn 3, the app could extend the cache through the first answer on turn 2. Turn 3 could then read the matching 1,216-token prefix while the entry is still available.

   </details>

9. Suppose instead that on turn 2 the app replaces the 192 tokens of earlier messages with a 32-token summary. The 1,024-token guide still earns a cache read, the new question is 64 tokens, and there are no cache writes. How many input tokens count on this call, and how are they priced?

   <details>
   <summary>Answer</summary>

   The call has 1,120 input tokens (1,024 + 32 + 64). The guide’s 1,024 tokens get the cache-read price. The summary and question contribute 96 tokens at the ordinary input price. The new reply is charged separately as output.

   </details>

# Sources

- [OpenAI guide to prompt caching, eligible prefixes, pricing, and retention](https://developers.openai.com/api/docs/guides/prompt-caching)
- [OpenAI guide to conversation state and billing for chained responses](https://developers.openai.com/api/docs/guides/conversation-state)
- [OpenAI guide to counting tokens in a formatted request](https://developers.openai.com/api/docs/guides/token-counting)
- [Claude guide to prompt caching, minimum lengths, and lifetimes](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [vLLM guide to automatic prefix caching and its performance limits](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/)
- [vLLM design for caching and evicting prefix blocks](https://docs.vllm.ai/en/stable/design/prefix_caching/)
- [Hugging Face Transformers guide to the KV cache during generation](https://huggingface.co/docs/transformers/main/cache_explanation)
- [vLLM guide to GPU memory for the KV cache](https://docs.vllm.ai/en/stable/configuration/optimization/#gpu-memory-utilization)
- [vLLM setting for offloading KV data to CPU memory](https://docs.vllm.ai/en/stable/configuration/engine_args/#kv-offloading-size)
- [Cloudflare guide to caching complete model responses](https://developers.cloudflare.com/ai-gateway/features/caching/)
- [NVIDIA guide to measuring inference latency and time to first token](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts/)
