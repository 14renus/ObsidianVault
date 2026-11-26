[[ML MOC]]
**Tags**:: #transformers #intro
**Links**::

Inputs
- Tokenized
- Mapped to [fixed](https://docs.google.com/presentation/d/1E9Z89ShFxm4cR6diFofE_YMeXs_FbFUoSdlDMdT2Ud4/edit#slide=id.g8c419ee49d_0_82) embedding (can be trainable?)
- Linear projection (trainable)

Self attention Q, K, V [presentation](https://docs.google.com/presentation/d/1jmOc_XHtEwk39y3A1wxzV-dZtSftEgmjHanBAM32GNA/edit#slide=id.g2bad3a61895_0_2445) ([summary slide](https://docs.google.com/presentation/d/12HrXrtXrHUT0ic7CpFDsW81egDzIZPWcDIU3xqBEc6s/edit?resourcekey=0-7TE4cHpp07EPgIn96kQYfQ#slide=id.g1d8803b7ffd_0_171)) [article](https://machinelearningmastery.com/the-transformer-attention-mechanism/)

**![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeELJRxDtsZzQbXYya9V2Xqh67BEAbuYR686DodwkIxOMXj706A0_T0GvUslJWg3PCkS5MU0JTrn-1IdcK3DUv8FYp2uVEuJN1X6wUpyLpRYytVEVA7Sh5f1-qKwRkaUVTNr9nEBkGzl4owLDhC1X301wU1uA?key=g-eWWIDbQJUh7UczcvLWRg)**

**

- One self attention head
- Linear projection of token embeddings by Q, K, V
- Attention weights per query Q for each key K
	- [Similarity](https://docs.google.com/presentation/d/1jmOc_XHtEwk39y3A1wxzV-dZtSftEgmjHanBAM32GNA/edit#slide=id.g2bad3a61895_0_1108) Q x K
	- Masked (optional)
	- Scaled and softmax
	- Attention weights x V = [weighted average](https://docs.google.com/presentation/d/1jmOc_XHtEwk39y3A1wxzV-dZtSftEgmjHanBAM32GNA/edit#slide=id.g2bad3a61895_0_1254) of values to represent query word
- Multi head
	- Concatenated output from multiple self attention heads
- Output
	- Hidden representation for each token Q
Transformer [presentation](https://docs.google.com/presentation/d/1kstUHV1oKBPcYMTlrA9E3iwcTgLJWlkbbW3LEqNO3o8/edit#slide=id.p) (google one: [presentation](https://docs.google.com/presentation/d/1sVHAnjg5uE_ZvxN6-ts_sHFQ5BVrdIu2r26xg-LkxeU/edit?resourcekey=0-CyUsZGlVd3hsqjCEuwaSFQ#slide=id.g1fc1621014b_0_173))

[Encoder](https://docs.google.com/presentation/d/1sVHAnjg5uE_ZvxN6-ts_sHFQ5BVrdIu2r26xg-LkxeU/edit?resourcekey=0-CyUsZGlVd3hsqjCEuwaSFQ#slide=id.g1fc1621014b_0_137) Definition
- N layers
- Each layer = multi head attention + feed forward, with residual connections in between
- Output: hidden/latent representation/embedding of each token
[Decoder](https://docs.google.com/presentation/d/1kstUHV1oKBPcYMTlrA9E3iwcTgLJWlkbbW3LEqNO3o8/edit#slide=id.g2bad0cd0634_0_382) Definition
- latent embedding (output of encoder) + n tokens of decoder output → predict n+1 token
- 1. Masked self-attention to run in parallel (otherwise training would have to happen one by one, 1 token to predict 2nd, 2 token to predict 3rd, etc)
	- Input: masked matrix of output sequence
	- Output: embeddings of expected output
	- Only during training, during inference, need to run one by one based on real decoder output
- 2. Cross attention
	- Input: decoder output as Q, encoder output as K and V
	- Output: embeddings of output tokens (ie. french tokens in the english-french translation example)
- 3. Feed forward, residual, normalization
- Repeat 1-3 N layers
- 4. Predict probability of n+1 token
	- Last output of decoder output (something like embedding of nth token)
	- Linear layer with output as same size as vocab
	- softmax