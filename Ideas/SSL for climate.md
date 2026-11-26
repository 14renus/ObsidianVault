#ssl 

# data
- 500 year long _piControl_ simulations which could be used with contrastive learning to reduce the training samples required for neural network architectures [[ClimateBench]]
- even simplified simulations can be useful
	- [arthur szlam] claims even LLMs can create simulations (emmanuel says for time series)
- models can decide itself which data it needs to improve itself [arthur szlam]
# methods

different pretraining tasks for different downstream tasks ([[SSL for time series survey]])
- would need to read some of the specific papers that relate pretraining to downstream tasks

loss function for physics 
- like [PeCO](https://arxiv.org/abs/2111.12710) adds perceptual loss to MLM (vs. just pixel loss)

# ideas
inductive bias take advantage of seasonal, periodic, trend, and frequency domain ([[SSL for time series survey]])
 -  page 13,  section 7.2
 - can we use this knowledge when designing pretraining tasks

can ssl or [[transfer learning for climate]] help with out-of-climate generalization ([[Pushing the frontiers in climate modelling and analysis with machine learning]], )
- one approach [[Climate-invariant machine learning]] transforms inputs/outputs to be invariant to climate trend

# problems 

help handle missing/sparse data (instead of interpolation) ([[SSL for time series survey]])
- section 7.3


