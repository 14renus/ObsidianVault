#  [[moment matching distillation]] v2 (david)

take noisy input x_t
- interpolation between clean data + pure noise

make big jump to x_0

in normal denoising: predict expectation of x_0 given x_t
but student wants to actually predict x_0
- generates a sample directly

train aux model (init from teacher)
- predict x_0 of student, given x_s


# RMMD

because it's a good estimation for the KL between teacher and student path

can use for RL


