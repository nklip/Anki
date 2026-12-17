# Inference. Prefill

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**Prefill is the phase when a language model processes your input, called the prompt, and scores possible ways to start its reply.**

You type “The cat sat” and get “on the mat.” Follow what the model computes, what it saves and what a later request can reuse.

1. [Where does prefill fit?](#1-where-does-prefill-fit)
2. [What does prefill produce?](#2-what-does-prefill-produce)
3. [How can the model read the prompt in parallel?](#3-how-can-the-model-read-the-prompt-in-parallel)
4. [When does the first output enter the cache?](#4-when-does-the-first-output-enter-the-cache)
5. [What work can prefix caching skip?](#5-what-work-can-prefix-caching-skip)
6. [What makes up the first wait?](#6-what-makes-up-the-first-wait)

## 1. Where does prefill fit?

The model reads text in pieces called **tokens**. A token can be part of a word. Here each word is one token.

| Term | What happens in this example? |
| --- | --- |
| **Prefill** is a processing phase. | The model reads `The cat sat` and scores possible next tokens. |
| The **key–value (KV) cache** stores results. | It keeps the numbers the model needs from `The cat sat` while writing `on the mat`. |
| **Prefix caching** lets requests share work. | A later prompt starting with `The cat` may reuse the KV entries for those two tokens. |

Follow the top path to the first choice, `on`. The return arrow continues the same reply.

![where-this-fits.svg](images/where-this-fits.svg)

**Prefix caching is optional.** The model can use its KV cache even on the very first request.

## 2. What does prefill produce?

Start with an empty KV cache. Our **decoder-only transformer** processes the prompt through a stack of **layers**. Each layer builds on the previous one. Follow one column per token.

![prefill-results.svg](images/prefill-results.svg)

- **At every position**, each layer saves two lists of numbers, a **key** and a **value**, in the KV cache.
- **At the last position**, `sat` carries information about the whole phrase. The model uses it to score the next token.

## 3. How can the model read the prompt in parallel?

The model knows all three tokens up front, so each layer can process them together. **Attention** lets each position draw information from other positions. A rule called the **causal mask** restricts it to itself and earlier positions.

Read across the `cat` row. The mask blocks access to `sat`.

![prompt-visibility.svg](images/prompt-visibility.svg)

Changing `sat` to `ran` leaves the first two positions unchanged. That makes their results reusable.

## 4. When does the first output enter the cache?

A **decoding strategy** chooses a token from the raw scores, or **logits**. Here **greedy decoding** picks the highest score. Compare the bars, then check where each cache row ends.

![first-choice.svg](images/first-choice.svg)

In this example, `on` wins with a score of `2.4`. The app can send it right away. **The cache still ends at `sat`.** The model has only processed the prompt.

If the reply continues, [**decoding**](../Inference.%20Decoding/Readme.md) begins. The model processes `on`, adds its keys and values to the same cache and scores what follows “The cat sat on.” Now the rule can choose `the`.

## 5. What work can prefix caching skip?

A **prefix** is a sequence of tokens at the start of a prompt. Suppose the server saved the KV entries for `The cat sat`. Compare each new prompt from the left.

![matching-start.svg](images/matching-start.svg)

For “The cat ran,” prefill processes only `ran` using the saved entries for `The cat`. The model still generates a fresh reply. In “The dog sat,” only `The` matches. The model must process `sat` again because it now follows `dog`.

Servers such as vLLM reuse whole groups of tokens called **blocks**. A short match may save no work. See [Inference. Prefix cache](../Inference.%20Prefix%20cache/Readme.md) for a longer example.

## 6. What makes up the first wait?

Here the app receives one token at a time. Compare the first wait with the next two gaps.

![reply-timing.svg](images/reply-timing.svg)

**Time to first token (TTFT)** runs from sending the request until `on` arrives, here 500 milliseconds (ms). It includes prefill, time in the server’s queue and network travel. A longer uncached prompt usually takes more work. Reusing a long prefix can shorten this wait.

**Inter-token latency (ITL)** is often the average gap between output tokens. Here `the` arrives at 560 ms and `mat` at 620 ms, so both gaps are 60 ms. [Inference. KV cache](../Inference.%20KV%20cache/Readme.md) shows what the model reads during each gap.

## Check your understanding

Use the scores and times for “Birds fly south.” Each word is one token.

![prefill-practice.svg](images/prefill-practice.svg)

1. Prefix caching is off. Can the model still use a KV cache?

   <details>
   <summary>Answer</summary>

   Yes. Prefill processes the whole prompt and fills the KV cache for this reply. Only reuse across requests is off.

   </details>

2. Which position supplies the scores for the first output, and which positions contribute to the cache?

   <details>
   <summary>Answer</summary>

   The scores come from `south`, the last prompt position. All three positions contribute keys and values at every attention layer.

   </details>

3. Can `fly` use `south` during prefill?

   <details>
   <summary>Answer</summary>

   No. The mask lets `fly` use only `Birds` and `fly`, even when all three positions run together.

   </details>

4. Which token wins under greedy decoding? When does it enter the cache?

   <details>
   <summary>Answer</summary>

   `in` wins with 1.6. It enters the cache when the model processes it to predict the following token.

   </details>

5. A new request for “Birds fly north” reuses the entries for `Birds fly`. What does prefill still process?

   <details>
   <summary>Answer</summary>

   Only `north`. Prefix caching supplied the first two tokens’ keys and values.

   </details>

6. How long was the first wait? How long was the next gap?

   <details>
   <summary>Answer</summary>

   The first wait was 320 ms. The gap was `400 − 320 = 80 ms`.

   </details>

# Sources

- [NVIDIA, Inference optimization](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/)
- [Hugging Face, Tokenization algorithms](https://huggingface.co/docs/transformers/en/tokenizer_summary)
- [Hugging Face, How caching works](https://huggingface.co/docs/transformers/en/cache_explanation)
- [Hugging Face, Generation strategies](https://huggingface.co/docs/transformers/en/generation_strategies)
- [vLLM, Automatic prefix caching](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/)
- [vLLM, Matching full blocks](https://docs.vllm.ai/en/stable/design/prefix_caching/)
- [NVIDIA, Inference benchmarking](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts/)
