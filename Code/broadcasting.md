tags:: #torch

### OOM caused by broadcasting?

input: (batch, nmembers, ... , lat, lon)

#### problem
def wmae(self, x, y=0):
	"""Latitude weighted mae error."""
	return (x - y).abs().mul(self.lat_coeffs).mean((-2, -1))

self.dispersion = self.dispersion + (
	self.wmae(pred.unsqueeze(1), pred.unsqueeze(2)).mean((1, 2)).sum(0)
)

#### solution
loop