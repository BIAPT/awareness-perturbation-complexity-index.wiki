Here is the second attempt at making a dynamic reconfiguration index.
Previously we used the following formula to make our index: `dri_dpli = sum(BvR) / (w1*(sum(BvA)) + w2*(sum(RvA))) where w1 and w2 = 1`

This was good to be able to quantify what we saw in the matrices however it was problematic since we had such a short range. Here is what we had previously for each WSAS participant:

![dPLI-DRI-1](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/dpli_dri_1.png)


***

Now we changed the formula to have the following:
`dri_dpli = 2*sum(BvR) - (w1*(sum(BvA)) + w2*(sum(RvA)))`

![dPLI-DRI-2](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/dpli_dri_2.png)

Which allows us to see better the difference between the participants.