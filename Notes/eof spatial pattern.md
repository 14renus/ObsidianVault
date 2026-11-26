https://climatedataguide.ucar.edu/climate-tools/empirical-orthogonal-function-eof-analysis-and-rotated-eof-analysis

 Typically, the EOFs are found by computing the eigenvalues and eigenvectors of an anomaly covariance matrix of a spatially weighted field.  and how it looks like when plotted

**spatially weighted field**: multiply the data at each grid point by the square root of the cosine of its latitude

**anomaly**: mean state is rarely the focus (e.g., the tropics are always warm). You want to study the _variability_—how the climate deviates from the norm
-  $X$ = spatially weighted data matrix of size $M \times N$ ( $M$= number of spatial grid points , $N$ ==  number of time steps). anomaly matrix $X'=X-\bar{X}$

**covariance matrix**: how every single spatial grid point varies in tandem with every other grid point over time. $C$ = $M \times M$ covariance matrix

**computing the eigenvalues and eigenvectors**: eigendecomposition on the covariance matrix $C$
- ****Eigenvectors / **EOFs**. Each eigenvector is a static spatial pattern representing an independent (orthogonal) mode of variability in the dataset.
	- plot an individual eigenvector by reshaping its $M$ values back onto your 2D latitude-longitude grid
	- The map shows a "seesaw" of correlated variability. For instance, EOF 1 of sea level pressure in the North Atlantic reveals the North Atlantic Oscillation (NAO): a massive red blob over the Azores and a massive blue blob over Iceland. This means that historically, when pressure is higher than normal in the south, it is simultaneously lower than normal in the north
- **Eigenvalues ($\Lambda$):** A diagonal matrix where each value dictates the total variance explained by its corresponding EOF.