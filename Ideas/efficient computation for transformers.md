Ref:[decoder-only-transformers-the-workhorse](https://cameronrwolfe.substack.com/p/decoder-only-transformers-the-workhorse)

parallel FFN and attention blocks in transformer layer
- **Parallel blocks.** Alternative block structures have been explored within the literature as well. For example, Falcon [14] and PaLM [24] use a parallel transformer block structure that passes input through the attention and feed-forward layers in parallel instead of in sequence; see below. Such an approach lessens the communication costs of distributed training[14](https://cameronrwolfe.substack.com/p/decoder-only-transformers-the-workhorse#footnote-14-142044446) and is found by both models to yield no noticeable degradation in performance. 

RMSNorm
- 10-50% more efficient than layer normalization despite performing similarly, which has led models like LLaMA [30] and LLaMA-2 [11] to adopt this approach. 

grouped query attention (GPA):
- share K V linear projects amongst groups of queries in multi head attn
	- instead of performing a separate projection for each head, groups of heads share the same projection matrix for keys and the same projection matrix for values
