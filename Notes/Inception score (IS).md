measures: model class balance and sharp distinct images

https://ahujaniharika95.medium.com/inception-score-is-and-fr%C3%A9chet-inception-distance-fid-explained-2bc28a4faea7

# 1. pass gen images through  inception model

  inceptionv3  : pretrained image classification model
 -  pretrained on the ImageNet dataset and has 1000 classes/labels.
 - output: probability of the image over each class/label is calculated.
# 2. compute [[KL Divergence]]  between p(y|x) and ^p(y)

- p(y|x) : conditional distribution of label given image x
- ^p(y): marginal distribution of labels y over the dataset

## can break it down into entropy

$$\mathbb{E}_{x \sim p_g}\big[ D_{\text{KL}}\big(p(y \mid x) \,\Vert{}\, p(y)\big) \big] = H(y) - \mathbb{E}_{x \sim p_g}[H(y \mid x)]$$

- low conditional entropy **$H(y \mid x)$**: sharp and confident probabilities at specific class for an image
- high marginal entropy $H(y)$: diversity over all labels

high inception score is good: Here, you are measuring how much **each individual image's** class prediction $p(y \mid x)$ differs from the **overall batch average** $p(y)$.