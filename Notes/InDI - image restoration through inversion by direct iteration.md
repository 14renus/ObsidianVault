Sep 23, 2024

Image restoration tasks
- denoising
- superresolution
- deblurring

recent advances are mostly from generative modeling

Inverse problem:
y: noised image, LQ=low quality
x: clean
n: noise
A: transformation
Ax + n

### Variational formulation - previous work:
- gan/vae
- diffusion

### Regression formulation
- minimize L2 loss - reconstruction pixel error
- con:
	- regression to the mean issue
	- recovered image is an average of the possible solutions to the problem
	- ill-posed inverse problem: many-to-one (many solutions from one input)

### InDI formulation - iterative restoration
- inspired by diffusion, but start from y directly
	- in diffusion, start from fully noised image and provide y as condition
- similar to rectified flow?
- split into small steps (lead to less regression to mean effect)
	- $x_t$ = (1-t)x + ty,   t between [0,1]
	- $x_0$: clean image, $x_1$: noised image, y
	- model learns to predict $x_{t-\delta}$ from $x_t$
	- loss function l2 loss

found:
- just going from LQ to HQ, didn't too work
- need to start with adding some noise $epsilon$ to LQ image

depends on p(t): scheduler
