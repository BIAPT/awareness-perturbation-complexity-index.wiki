We previously changed the definition of the dpli-dri to be `dri_dpli = 2*sum(BvR) - (w1*(sum(BvA)) + w2*(sum(RvA)))`. This gave us the following result:

![dPLI-DRI-2](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/dpli_dri_2.png)

However Dr. Blain-Moraes put forward the idea to weight more heavily the differences that crossed the 0.5 threshold. This shift during anaesthesia is a an important feature.

To take this into account we went with a different way of constructing the similarity matrices.

## Weighted Lead/Lag Shift Similarity Matrices
Given two matrices `matrix1` and `matrix2` which are dPLI matrices at different states.

```matlab
    shift_matrix1 = matrix1 - 0.5;
    shift_matrix2 = matrix2 - 0.5;
```


``` 
    % Here we want to have make a matrix that will give us a 1 for crossing
    % over and a 0 for not crossing over
    % We check which index in both shifted matrix are positive
    pos_matrix1 = shift_matrix1 > 0;
    pos_matrix2 = shift_matrix2 > 0;
    % We then add these two, we will get a value of 1 (one positive one
    % negative), 2 (both positive) or 0 (both negative)
    sign_matrix = pos_matrix1 + pos_matrix2;
    
    % To get the amount of crossing we put zeros everywhere and then only
    % modify the cross matrix for the index that are actually crossing.
    amount_crossing_matrix = abs(shift_matrix1 - shift_matrix2);
    cross_matrix = amount_crossing_matrix.*(sign_matrix == 1);
    
    % Finally to calculate the weight matrix we put the cross matrix
    % through the tanh function. Should give 0 for 0 values and a positive
    % value for positive input saturating at 1. We then shift that matrix
    % by 1 and weight it by the shift_weight. This will give us a 1 for the
    % region which don't cross and a scaling proportional to the amount of
    % crossing for actual cross.
    weight_matrix = shift_weight*tanh(cross_matrix) + 1;
    
    % We finally multiply the naive version of the similarity matrix with
    % the weight matrix.
    sim_matrix = 1 - (abs(matrix1 - matrix2).*weight_matrix);
```