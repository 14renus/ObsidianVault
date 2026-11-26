Tags:: #transformers #intro 
# goal


function f(x,ℓ) for an item x and its position ℓ
# absolute

sin 
 add pos embeddings of dimension `d` to each token

+simple to implement
+computationally efficient
-fail to generalize to sequences that are longer than those seen during training (must pretrain the LLM over longer sequences)

# relative
add bias to attention matrix (relationship between Q and K)
bias = relative position between q and v
learned bias

goal: function such that, for two items $q$ and $k$ at positions $m$ and $n$, the inner product between $f(q,m)$ and $f(k,n)$ is sensitive only to the values of $q$, $k$, and their **relative position $m−n$**.

+with k (after max relative position, same bias), generalize to longer sequences
-computationally expensive
- additional computational step in the self-attention layer, where the positional matrix is added to the query-key matrix
- As each additional token alters the embedding for every other token, this complicates the effective use of key-value caches in Transformers

# RoPE (rotary)
https://blog.eleuther.ai/rotary-embeddings/

hybrid of absolute and relative positional embedding

rotate by angle of M$\theta$ 
- where M is absolute position and $\theta$ is some angle 
rotation is applied to the query and key vectors in the self-attention mechanism
-  changes absolute position but not relative position of q and k

why it works: the dot product used in self-attention will have the property we are looking for, preserving relative positional information while discarding absolute position.
# ALibi