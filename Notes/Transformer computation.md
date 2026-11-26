
# num of params

$d$ : embedding dimension
for linear and attention layers: $d_{in}$ x $d_{out}$

to project Q, K, V, need to take each token 1X$d_{in}$ and project to 1X$d_{out}$
which requires weight matrix of :  $d_{in}$ x $d_{out}$


