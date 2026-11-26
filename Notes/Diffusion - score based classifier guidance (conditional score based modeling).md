Tags:: #generative #intro #scorematching 

*Song et al. ICLR 2023*

https://www.youtube.com/watch?v=wMmqCMwuM2Q

aka. classifier-free guidance
- class-conditional generation 
- controllable generation
used in all image gen ie. DALLE-2, Imagen 
# Inversion distribution
have a forward model p(y|x): image classifier that produces label y given image x

p(x|y) - want to sample from conditional distribution
- given label y, produce image x 

bayes rule:
p(x) * p(y|x) / p(y)
- we have p(x) and p(y|x) from forward model
- but not normalizing constant p(y)

so we can use bayes rule for score functions instead:
- take the log and gradient of both sides
$$\nabla \log p(x|y) = \nabla_x \log p(x) + \nabla_x \log p(y|x) - \nabla_x \log p(y)$$
$$\nabla \log p(x|y) = \nabla_x \log p(x) + \nabla_x \log p(y|x)$$
since, p(y) is constant so last term $\nabla_x \log p(y)$ = 0

## in practice

2 Terms:
1. $\nabla_x \log p(x)$ <-- unconditional score model $s_{\theta} (x)$
2. $\nabla_x \log p(y|x)$ <-- gradient of log forward model, can be computed with back propagation or analytical method when gradient is tractable

nice pro:
- score is composable so we can have one unconditional score model for score of p(x)
- switch out forward model p(y|x) depending on the application
# Downstream tasks
## Inpainting
task: p(x|y)
- given: control signal partial image y 
- output: generate complete image x

in this case, forward model p(y|x) can be directly specified - no need to train separate model
can use same unconditional score model
## image colorization
gray image -> color image

control signal: gray image
forward model p(y|x) can be directly specified
## stroke painting -> real image
control signal: stroke painting
forward model p(y|x) can be directly specified
## language guided image generation
control signal: caption
forward model p(y|x) is image captioning model

## medical image reconstruction
goal: use as few xrays as possible to reduce radiation
control signal: medical image

forward model is given by physical simulation

eval metric: [[PSNR]], [[SSIM]]

fully unsupervised
not specific to experimental setting


