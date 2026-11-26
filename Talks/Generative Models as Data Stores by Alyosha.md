by [[Alexei A. Efros (Alyosha)]] at [[CVPR @ Paris 2025]]

#generative 

Data attribution: see in training what influences generated image ([[Sheng-Yu Wang]] et al. ICCV 2023)
-  magic maybe in the data rather than model -- "fancy interpolation"
- eg. geolocation
	- im2gps (nearest neighbors) : 6 million data points
	- plaNet (deep nn) : 91 million data points
		- need to compare to similar data size
		- when they did on 6.2 mill, not as good

[[Alision Gopnik]]: AI are cultural technologies not intelligent agents
- sponges that absorb and reflect culture
[[Philip Isola]]: gen models are data++ and computational controls

Diff models as data mining tools
- Experiment: given same noised latent image, prompt US vs plain image : difference in generated image show important characteristics that distinguish US

Visual Jenga
- argument: scene understanding is not just pixel segmentation, or depth estimation or object detection
	- but counterfactual: what happens if?
- simple idea of correlation: P(cat | table) << P(table | cat)
- always compare to ChatGPT: did well with instructions, failed with the actual image editing

Dust3R:
- combine 3D reconstruction with large dataset
- Task: given 2 images --> reconstruct

vs Cut3R: online reconstruction
- Task: 1 image, 1 state --> reconstruct 3D scene
- RNN type memory (compressed state of previous knowledge)
- limitation: memory state

Question from crowd: how to enforce apple-to-apples comparison?
- just be humble that data might be heavy lifters
- good to be aware
- might not always be possible to do apples-to-apples

Action items
- think about probing system for my prob?
- [[Atmorep]] foundational model does inpainting

to learn:
- diffusion always noise in latent space?

