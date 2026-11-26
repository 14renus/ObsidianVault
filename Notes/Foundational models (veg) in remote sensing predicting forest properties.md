[[Climate MOC]]
**Tags**:: #remotesensing #kayrros #foundationalML #ml #talk
**Links**::
Sarah Brood
## A14Forests 
Forest Carbon Sequestration
forest inventory
- heights, count, species, cover
- disturbances, changes
challenges
- limited labels (high cost) - compromise on resolution
- diversity in labels

## Foundational models
pretrained models
self supervised
adaptable across downstream tasks

#### pretext: learn context
- masked reconstruction
- next token prediction
- contrastive learning
#### usage: downstream task
1. zero shot
2. finetune

## previous work
IBM/NASA = PRITHVI 

 limitations
 - no lidar data
 - embeddings only as patch scale

## idea: vegetation foundation models
Ibrahim Fayad

#### Dense unsupervised
- minimize distance between pixel and GEDI waveform
didn't work
#### DUNIA
- reconstruct leaf off (winter) and leaf on (summer) image
- reconstruct GEDI waveform
- VICReg loss between pixel and waveform

GEDI waveform = lidar waveform

downstream
retreive waveform from embedded image
can get height from waveform
zero shot

## Her work: temporal dimension
temporal dependent properties in vegetation 
eg. change detection

time series of satellite data -->cnn embedding of frame --> try to reconstruct embedding

idea: masked attention in encoder, force attention on temporality

other directions:
- how to leverage off-the shelf foundation models
- domain adaptation?
- different modalities/sensors -- biggest problem


