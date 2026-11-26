
### 1. The Ambiguity Problem (The "One-to-Many" Mapping)
- One-to-Many" Mapping: Billions of different clean images could have possibly resulted in that specific blob of noise.
- if you ask the model: "What was the original clean image $x_0$ that created this noise?", model has _no idea_ which of the billions of images you want.

**During Training:** The model sees the _specific_ $x_0$ that generated the $x_t$. It calculates the loss based on that one true answer.
**During Inference:** The model has _no idea_ which of the billions of images you want.

### 2. The "Blurry Average" Effect

- diffusion models are typically trained using **Mean Squared Error (MSE)** loss
- learn to predict the **conditional expectation** (the average) of all possible clean images that could have produced the current noisy input.
	- $\text{Model Prediction} \approx \mathbb{E}[x_0 | x_t]$

If you take just **one step** from pure noise, you get that generic blurry blob (the average of the dataset). You need the 500 steps to gradually break the symmetry and make "decisions