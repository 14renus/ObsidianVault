https://arxiv.org/html/2409.13955v1

NOs - mapping between infinite-dimensional function spaces
- learn the solution operator for an entire family of PDEs

zero-shot weather downscaling
- model trained with a (small) upsampling factor
- tested on HR output at an unseen and higher upsampling factor

Swin-Transformer-based approach mostly outperforms all neural operator models


# neural operators
FNO
- fourier

UNO
- faster trainingof FNOs
- adopt U-Net

AFNO
- transformer model
- replace self-attention with FNO for efficient token mixing

CNO
- adapt CNN
- UNet
# dataset
1. LR ERA5 --> HR ERA5
2. LR ERA5 --> HR WTK

# metrics
Error
- MSE
- MAE
- IN : [[L-Infinity norm  (𝐿-∞ norm) (IN)]]
- [[PSNR]]
kinetic energy spectrum
- 
