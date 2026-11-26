3 ways to reduce nn size
- oldest: pruning
- distillation: student teacher
- dynamic sparse training: start with really sparse network, 
	- during training update support (weights you want to keep) while doing the training

# pruning
## OBD 
yann le cunn, 1989

id and remove least important weights

assumption
1. train nn until converge 
2. assume hessian of nn is diag
	1. no interactions between params

### OBS
drops diagonality assumption

saliency score: which one will have little effect on the weights
- if: prune weight, update other weights

but: when remove weight, need to update weights after

# dynamic sparse training
## rigging the lottery
1. remove wights with biggest magnitide
2. add back connections with biggest gradient (loss)

empirical
accelerates training, 
but get same performance as just choosing the support and training it - so dont get advantage for inference acceleration

## structured sparsity
groups of params are sparse - to actually reduce memory costs

makes it practically useful for executing model -also 
## Dystil
sparsity control (without manual lambda)


group = box of matrix params
f(x): l-smooth for some quantity L (lipshitz cont)
- strongly convex
group lasso regularizer: encourages groups of weights to go to 0
- l2 norm of groups of weights

