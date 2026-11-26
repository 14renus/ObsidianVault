[[ML MOC]]
**Tags**:: #fairness #ml
**Links**::

(Kayrros work shop)
Nicolas Schreuder
## Group fairness paradigm
observations: feature X, sensitive attribute S, label Y ~ P(X, S, Y)

fairness through awareness (disparate treatment) - can make prediction taking into account S
fairness through unawareness - prediction only depend on un-sensitive features
## Definitions of fairness

### classification
#### demographic parity (DP)
given classifier f(Z)
P(f(Z)=1 | S=0) = P(f(Z)=1 | S=1) 

independence between output and S

prediction rate is same for 2 groups
random variable f(Z) is independent of S

P(f(Z) = 1 | S = 0) = P(f(Z) = 1 | S = 1) 

#### equalized odds
P(f(Z) = y | Y=y, S=0) = P(f(Z) = y | Y=y, S=1)   for all y in {0,1}
equal true positive and true negative rates
requires more knowledge about distribution
#### equal opportunity
maybe equalized odds is too strong - dont need to be fair for people not qualifed for the job
P(f(Z) =1 | Y=1, S=1) = P(f(Z) =1 | Y=1, S=0) 
equalize true positive rate
(focused on people qualified for the job)
## Methods
### preprocessing
find feature representation Z that is independent of S
### in processing
enforce fairness constraint in learning objective
### post processing
given base algo f, find transformation so that T(f) satisfies fairness constraint

open question
- can we repurpose fairness constraints/methods for other applications?
- correct for some kind of bias - make algorithms more robust to different bias?
- eg. high energy physics - input has variables that dont want to influence output 