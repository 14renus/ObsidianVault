[[Diane Larlus]] at [[CVPR @ Paris 2025]]

What makes a good representation?
- compact
- invariant for properties you don't care about
- discriminative for properties you do care about
- generalizable

Variations of downstream tasks (Axes)
1. Domains eg. other styles (natural image vs cartoon)
2. Concepts eg. other animals
3. Tasks eg. classification

Can test generalization of model on one of these axes at a time
- _ImageNet-CoG is a benchmark for concept generalization_

Multi-teach distillation - UNIC: universal model for classification ([[Mert Bulent Sariyildiz]] ECCV 24)
- distill intermediate outputs (strong encoders)
- multiple heads of student, one per teacher
- improvements
	- standardize teacher outputs
	- different embedding levels
	- teacher dropping - when loss for one gets low, focus on learning other teachers

Thought:
- can I apply multi-teacher to climate models?
	- learn strengths from each
	- prob: if don't trust a certain teacher on certain domains