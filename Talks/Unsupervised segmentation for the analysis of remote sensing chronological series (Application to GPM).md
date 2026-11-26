vibroloth sambath: under the supervision of Cécile Mallet, Nicolas Viltard, Laurent Barthès, and Audrey Martini.

segmention of TB:  **Brightness Temperature** - measure of the radiation emitted by an object, which, in meteorology, can be used to estimate the temperature of cloud tops or other atmospheric features

swath data: have colocated pixels already

input: channels
- diff spatial resolution
# 0. supervised
DRAIN is reference algorithm - gives rain intensity per hour
- limitation: 
	- only one satellite :need transfer learning to apply to other 
	- misses low rain intensity
- uses: GMI as input
GMI product for SST

other could have used: gprof for rain, but uses other inputs besides GMI


# 1. unsupervised segmentation  modeling
Prev: CycleGan able to adapt the TB of another radiometer - but difficult to train
- input: 4 channels, output 4: channels
- adapt ssmis to gmi
### pixel-wise approach
- distance based eg. k-means

### other: non pixel wise approach
convolution
#### 1) pseudo labels
feature extraction (eg. unet)

loss:
- feature similarity between adjacent pixels
- continuity loss

#### 2) reconstruction of input
loss function: reconstruction loss
encoder + decoder
masked auto encoder

#### 3) contrastive 
compare/contrast images - distance 

## assign class
assign class to cluster by:
	- use DRAIN to assign rain classes - by how many rain pixels from drain in cluster
	- some dependence on quality of DRAIN

## model selection
scoring to choose top performers 
- look at rain/no rain scores
- hard to do more than 2 classes (low rain, high rain) - each model might cluster into different ranges

training model is not indicative of performance
choose 2 external variables: precip and sea surface temp (SST)

### precip
use DRAIN as ref rain data
choose rain classes 
good robustness between diff orbits
### SST

# 2. Validate obtained segmentations have physical characteristics

2. DRAIN is used as a reference to compare


## regional level  precip
from IPCC regions - chose 2 WAF(western Africa) & BOB (Bay of Bengal)
count of cain class pixels per month 
## global level precip
only over ocean
** have difficulties distinguish ice + precipitation on the surface

# 3. Application of remote sensing series
study evolution of classes in GMI data - longer dataset - to draw meaningful conclusions

count pixels events over years - look at MK trend
found inc trend with DRAIN - but don't know if bc longer events, more events, or bigger area

trends coherent with IPCC

# improve DRAIN
add extra channel of GMI - 19 GHz
- improve strong rain
- degrades performance on continent
multi task learning
- rain intensity + another var
- tricky: didn't improve precipitation
attention mechanism to unet
- improved heavy rain intensity
- might have some potential


# Future

** ML moves fast - now that method in place - can apply other models
** application to other satellites
** can also improve supervised algo beyond DRAIN - to improve assign class step of algo
** problem: confuse rain and ice on land surface --> maybe ensemble
** other labels - 
- only looked at rain intensity right now
- convective/stratoform
** would love domain adaptation from low to high, when low goes away


questions
- why skip connections in DRAIN?
	- conserving fine scale structure present in the precipitation input and output
- dependence/bias on DRAIN 
	- DRAIN: misses low rain intensity
- precip. is a continuous field, why put into discrete classes?
	- to measure trends
- why not try all 13 channels as input
	- then interpretation of clusters becomes more tricky
- instead of trend lines on full data
	- fit to the seasons
- loss function :
	- choice is diverse for supervised learning
	- 