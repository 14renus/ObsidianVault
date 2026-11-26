NVIDIA
kamyar azizzadensesheli

tags:: #fourier 

presented by: guillaume

takeaway: framework makes sense if want to have flexibility in input/output grid
- but if have fixed grid, standard nn works better

definitions
1. function: maps vector to vector (traditional ML)
2. operator: map function to function (this framework)

handle data that is continuous in nature
represent functions independent of resolution (chose discretization)

neural operators 

learn convolution in fourier space:
- discrete nn layer --> continuous
	- matrix multiplication (sum of weight multiplications) --> integral kernal operator
- represent as convolution
- project to fourier space
- learn coefficients of the basis - in fourier domain
- inverse fourier: when need original - project back to original space

does this work on irregular grid?

to