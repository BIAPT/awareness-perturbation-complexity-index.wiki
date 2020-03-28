This is the first attempt at building the dpli-dri index. Here what we did:
Here we assume that Baseline vs Anesthesia (BvA) and Recovery vs Anesthesia (RvA) have the same weight, which might not be the case depending on the amount of time the recovery took. The more general form is then:
`dri_dpli = sum(BvR) / (w1*(sum(BvA)) + w2*(sum(RvA))) where w1 and w2 = 1`. We might need to change these parameters depending on whatever prior we have.

# dPLI-DRI (1)
![dPLI DRI first attempt](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/dpli_dri_1.png)