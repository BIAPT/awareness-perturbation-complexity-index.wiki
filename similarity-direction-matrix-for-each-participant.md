These result were generated with [ex_05_generate_dpli_contrast_matrices](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/experiments/create_a_quantitative_index_of_dynamic_reconfiguration/create_rough_dpli_contrast_indexes/ex_05_generate_dpli_contrast_matrices.m). 

We have three similarity matrices we want to create: 
- baseline vs recovery
- baseline vs anesthesia 
- recovery vs anesthesia

The similarity matrix was calculated as follow: `sim_matrix = 1 - abs(matrix1 - matrix2)`.
If the matrix are highly similar channel-wise then they will have similar dPLI values and the max score of 1 will be achieved. If the matrix are highly dissimilar in the positive or negative direction we will get a number smaller than 1. At the extreme we have one channel a 1 in mat1 and a channel at 0 for mat2 which given 1 - 1 = 0.

The matrix are normalized within subject with min max. I used the hot colormap for this where bright yellow mean similar and dark means dissimilar.

WSAS02 and WSAS17 are excluded from this analysis since their data wasn't similarly structured than the others.
# WSAS05
![WSAS05 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS05_alpha_sim_dpli.png)

# WSAS09
![WSAS09 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS09_alpha_sim_dpli.png)

# WSAS10
![WSAS10 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS10_alpha_sim_dpli.png)

# WSAS11
![WSAS11 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS11_alpha_sim_dpli.png)

# WSAS12
![WSAS12 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS12_alpha_sim_dpli.png)

# WSAS13
![WSAS13 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS13_alpha_sim_dpli.png)

# WSAS18
![WSAS18 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS18_alpha_sim_dpli.png)

# WSAS19
![WSAS19 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS19_alpha_sim_dpli.png)

# WSAS20
![WSAS20 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS20_alpha_sim_dpli.png)

# WSAS22
![WSAS22 Alpha Similarity dPLI](https://github.com/BIAPT/awareness-perturbation-complexity-index/blob/master/.figure/dpli_dri/WSAS22_alpha_sim_dpli.png)