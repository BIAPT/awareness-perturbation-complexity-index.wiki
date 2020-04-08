We previously changed the definition of the dpli-dri to be `dri_dpli = 2*sum(BvR) - (w1*(sum(BvA)) + w2*(sum(RvA)))`. This gave us the following result:

![dPLI-DRI-2](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/dpli_dri_2.png)

However Dr. Blain-Moraes put forward the idea to weight more heavily the differences that crossed the 0.5 threshold. This shift during anaesthesia is a an important feature.

To take this into account we went with a different way of constructing the similarity matrices.

# Weighted Lead/Lag Shift Similarity Matrices
Given two matrices `matrix1` and `matrix2` which are dPLI matrices at different states.

First we will shift the original matrix by 0.5 to check for phase switch.
```matlab
    shift_matrix1 = matrix1 - 0.5;
    shift_matrix2 = matrix2 - 0.5;
```

Then we check which element of the matrix is phase leading or lagging
```matlab 
    pos_matrix1 = shift_matrix1 > 0;
    pos_matrix2 = shift_matrix2 > 0;
```
We sum up both boolean matrices to be able to tell the difference between lead/lag switch.
```matlab
    sign_matrix = pos_matrix1 + pos_matrix2;
```
Finally we check the amount of crossing over in the shift matrices
```matlab
    amount_crossing_matrix = abs(shift_matrix1 - shift_matrix2);
``` 
This will allow us to create a cross matrix which will have a number for channel connection that crossed the 0.5 threshold and 0 for region which didn't cross.
```matlab   
   cross_matrix = amount_crossing_matrix.*(sign_matrix == 1);
```

We then use the tanh function to weight more heavily shift in phase lead/lag using the shift weight variable which tells how much the boost should be (in this case we set it to 2).
```matlab
    weight_matrix = shift_weight*tanh(cross_matrix) + 1;
```
The weight matrix is then use to calculate the difference matrix which will reduce the similarity if we have phase lead/lag crossing.
```matlab
    sim_matrix = 1 - (abs(matrix1 - matrix2).*weight_matrix);
```
# Results for the similarity Matrices
## WSAS05
### Before
![WSAS05 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS05_alpha_sim_dpli.png)
### After
![WSAS05 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS05_alpha_sim_dpli_augmented.png)

## WSAS09
### Before
![WSAS09 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS09_alpha_sim_dpli.png)
### After
![WSAS09 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS09_alpha_sim_dpli_augmented.png)

## WSAS10
### Before
![WSAS10 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS10_alpha_sim_dpli.png)
### After
![WSAS10 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS10_alpha_sim_dpli_augmented.png)

## WSAS11
### Before
![WSAS11 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS11_alpha_sim_dpli.png)
### After
![WSAS11 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS11_alpha_sim_dpli_augmented.png)

## WSAS12
### Before
![WSAS12 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS12_alpha_sim_dpli.png)
### After
![WSAS12 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS12_alpha_sim_dpli_augmented.png)

## WSAS13
### Before
![WSAS13 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS13_alpha_sim_dpli.png)
### After
![WSAS13 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS13_alpha_sim_dpli_augmented.png)

## WSAS18
### Before
![WSAS18 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS18_alpha_sim_dpli.png)
### After
![WSAS18 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS18_alpha_sim_dpli_augmented.png)

## WSAS19
### Before
![WSAS19 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS19_alpha_sim_dpli.png)
### After
![WSAS19 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS19_alpha_sim_dpli_augmented.png)

## WSAS20
### Before
![WSAS20 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS20_alpha_sim_dpli.png)
### After
![WSAS20 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS20_alpha_sim_dpli_augmented.png)

## WSAS22
### Before
![WSAS22 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS22_alpha_sim_dpli.png)
### After
![WSAS22 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS22_alpha_sim_dpli_augmented.png)

From all of these figures what we can see is that there is a wider dynamic range for the weighted version which makes sense since we are weighting stuff down heavily.

When running the dpli-dri algorithm on these similarity matrices we get the following:

![dPLI-DRI-3](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/dpli_dri_3.png)

Which is similar to what we had before except with increased values everywhere. Also, the participant WSAS22 gained proportionally more dpli-dri. This participant had a different dpli similarity matrix than the other with high phase lead/lag shift only within the occipital region.