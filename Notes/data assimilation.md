# [[ERA5]]
$$
\min_{\hat{y}} \mathbb{E} [Q^{-1}|y_o-\hat{y}|Q +  R^{-1}|-H|(\hat{y})-x|R]
$$
where:

$y_o$ : initial guess (ESM output)
$x$:  obs
$\hat{y}$: reanalysis best guess

$Q$: covariance matrix where were should trust/not trust model
$R$: uncertainty of obs
$H$: operator on gridded output to get only locations of obs

every day there is a jump: corrects trajectory and then keeps going


# 4-D Var (olivier telegrand): 
windowed correction --> less jumps because corrects a window together to ensure better temporal coherence

but: computationally expensive
- anatase dream: differentiable ESM (ML-based) so that we can reduce computational cost to during minimization


soon ERA6