# what is EOF 
EOF analysis decomposes a dataset into a set of uncorrelated, orthogonal patterns
the field can be reconstructed by summing together a scalar loading of each EOF.

the first EOF is defined such that it describes the most variability contained in the dataset, and then each subsequent EOF describes less and less (while each being orthogonal to each other)



**eigenvector** = **EOF (Empirical Orthogonal Function)**
2D spatial grid

**eigenvalue** ($\lambda$) is a single, standalone number calculated for each eigenvector

**principal component** = actual data x eigenvector (2d)
- projected data onto first eigenvector

# calculation

anomalies
- spatial grid x time

covariance matrix:
- 

SVD -> eigenvector and eigenvalue (explain variance)
- first principal component: most dominant axis of variance
- 1 x spatial grid


PC1: data projected onto first eigenvector --> spatial maps
- anomaly at specific timestep (dot product) spatial --> collapse to 1D per eignen vector

M principal components:
- (time x space) x (space x M) = (time, M modes)
