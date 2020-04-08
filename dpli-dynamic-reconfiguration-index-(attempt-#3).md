We previously changed the definition of the dpli-dri to be `dri_dpli = 2*sum(BvR) - (w1*(sum(BvA)) + w2*(sum(RvA)))`. This gave us the following result:

![dPLI-DRI-2](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/dpli_dri_2.png)

However Dr. Blain-Moraes put forward the idea to weight more heavily the differences that crossed the 0.5 threshold. This shift during anaesthesia is a an important feature.

To take this into account we went with a different way of constructing the similarity matrices.

## Weighted Lead/Lag Shift Similarity Matrices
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