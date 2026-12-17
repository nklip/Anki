# Inference. KV cache

<sub>[Back to Artificial Intelligence](../Readme.md#content)</sub>

**A key–value (KV) cache stores numbers a language model can reuse as it writes.** The model processes text in pieces called **tokens**. With earlier results saved, only the newest token needs to go through the model.

Your **prompt** is “The cat sat.” The reply begins “on the mat.” Count each word as one token and track how much memory the reply needs.

1. [Where does the KV cache fit?](#1-where-does-the-kv-cache-fit)
2. [What are keys and values?](#2-what-are-keys-and-values)
3. [How does one new token use the whole phrase?](#3-how-does-one-new-token-use-the-whole-phrase)
4. [How much memory does each token add?](#4-how-much-memory-does-each-token-add)
5. [How can a server fit more replies in memory?](#5-how-can-a-server-fit-more-replies-in-memory)

## 1. Where does the KV cache fit?

**Within one reply**, [prefill](../Inference.%20Prefill/Readme.md) processes the prompt and fills the KV cache. Follow the return arrow. During [**decoding**](../Inference.%20Decoding/Readme.md), the model reads that cache and adds to it as it processes each new token.

![where-this-fits.svg](images/where-this-fits.svg)

**Across requests**, a server can reuse KV entries when a new prompt starts with the same tokens. This optional **prefix caching** reduces prefill work.

## 2. What are keys and values?

The model processes tokens through a stack of **layers**. In each layer, **attention** lets one token use information from other positions. It uses three lists of numbers, called **vectors**.

- A **query** describes what the current position is looking for.
- A **key** is what the query compares with at each position. A stronger match gives that position more weight.
- A **value** carries the information that the position contributes. Attention mixes the values using those weights.

Look at the query for `sat`. In this example, the key at `cat` is the strongest match. Its value gets 60% of the weight, so the number 8 contributes `0.60 × 8 = 4.8` to the sum.

![attention-mix.svg](images/attention-mix.svg)

Each layer saves its own keys and values. The next token brings a fresh query, so the old queries can be discarded.

## 3. How does one new token use the whole phrase?

Prefill gives us scores for the first choice, `on`. Read down the rows. The chosen token on the right becomes the next input on the left.

![decode-rows.svg](images/decode-rows.svg)

Each layer computes a query, key and value for `on`. The query compares with all four keys to decide how to mix the four values. The model can now score what follows “The cat sat on” and choose `the`.

With **causal attention**, each position can read only itself and earlier positions. Adding `on` cannot change what `sat` saw, so its entry stays valid. The cache grows while the model’s learned weights stay fixed.

With **full attention**, the new position still reads the whole past. As the text grows, those reads can take longer. A **sliding window** limits a layer to recent positions, so its cache can stop growing once the window fills.

## 4. How much memory does each token add?

In this two-layer model, each key and value contains two numbers. Each number takes two bytes. Count the boxes for one token, then compare the totals below.

![bytes-per-token.svg](images/bytes-per-token.svg)

One token adds `2 layers × 2 vectors × 2 numbers × 2 bytes = 16 bytes`. The prompt uses 48 bytes. Choosing `on` leaves the total at 48. Processing it raises the total to 64.

### A real example

An **attention head** performs one attention calculation. In Llama 3 8B, four heads share each set of keys and values. Both models below have 32 layers. The middle columns count numbers for one token in one layer. Each number takes two bytes.

| Model | Numbers in keys | Numbers in values | Cache for 4,096 tokens |
| --- | ---: | ---: | ---: |
| Llama 2 7B | 4,096 | 4,096 | 2 GiB |
| Llama 3 8B | 1,024 | 1,024 | 0.5 GiB |

Llama 3 8B uses `32 × (1,024 + 1,024) × 2 = 131,072` bytes per token. Multiply by 4,096 for half a gibibyte (GiB). One GiB is 1,073,741,824 bytes. The server may reserve extra space.

## 5. How can a server fit more replies in memory?

Imagine a server with room for 12 tokens in its graphics processing unit (GPU) memory. The phrase `The cat sat on the` uses five slots. Compare reserving all 12 slots for that reply with handing them out in **blocks** of four.

![cache-blocks.svg](images/cache-blocks.svg)

With **PagedAttention**, the approach used by vLLM, the server assigns blocks as needed. The first four tokens fill block 1. The fifth starts block 3, leaving three slots for the reply to grow. Block 2 is still free for another request.

A **block table** lists each request’s blocks in order. The server can use scattered free blocks even when no single gap can hold the whole reply.

## Check your understanding

The model has processed “Birds fly south in” and just chosen `winter`. Use the same 16 bytes per token and four slots per block.

![kv-practice.svg](images/kv-practice.svg)

1. Does reusing the keys for `Birds` within this reply prove prefix caching is on?

   <details>
   <summary>Answer</summary>

   No. This reply uses its own KV cache. Prefix caching lets another request reuse a matching start.

   </details>

2. When the model processes `winter`, which earlier vectors does it need?

   <details>
   <summary>Answer</summary>

   Each layer reuses its saved keys and values for all four positions. The query comes from `winter`.

   </details>

3. Why can the model reuse the entry for `south` after adding `winter`?

   <details>
   <summary>Answer</summary>

   Causal attention let `south` see only `Birds fly south`. Later words cannot change that calculation.

   </details>

4. How many bytes of KV data are there just before and just after processing `winter`?

   <details>
   <summary>Answer</summary>

   Four processed tokens use `4 × 16 = 64` bytes. Processing the fifth raises the total to 80 bytes.

   </details>

5. After processing `winter`, how many blocks does this request need? How many slots are unused in those blocks?

   <details>
   <summary>Answer</summary>

   Two blocks hold eight slots. Five are in use, leaving three empty in the second block.

   </details>

# Sources

- [Hugging Face, How caching works](https://huggingface.co/docs/transformers/en/cache_explanation)
- [vLLM, Automatic prefix caching](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/)
- [Vaswani et al., Attention Is All You Need, §3.2](https://arxiv.org/html/1706.03762v7)
- [Hugging Face, Cache strategies](https://huggingface.co/docs/transformers/en/kv_cache)
- [NVIDIA, Inference optimization and KV memory](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/)
- [Meta, The Llama 3 Herd of Models, Table 3](https://arxiv.org/pdf/2407.21783#page=7)
- [Kwon et al., PagedAttention, §4](https://arxiv.org/pdf/2309.06180#page=6)
