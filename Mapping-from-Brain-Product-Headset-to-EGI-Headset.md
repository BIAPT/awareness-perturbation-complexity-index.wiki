One of our participant `WSAS02` was recorded with the brain product headset which has 66 electrodes. All of our other participant were recorded with the high density EGI headset which has 129 electrodes. To be able to use this dataset along with the other we need to be able to find a mapping between the two.

This mapping was found by Danielle Nadin using the K-nearest-neighbour algorithm. Here are the findings.

# Maping
The KNN algorithm was run with K = 3, which gives us the three column we see in the table below. If we want a mapping based solely on the euclidean distance we can use `egi_nearest_1`, however some channels have the same labels in the two headset but are not necessary the nearest to one another. The column egi_location is the mapping where when the same label isn't the nearest it was picked anyway. In the dpli-dri study we are currently as of April 08 2020 using the egi_location column.

The mapping file `bp_to_egi_mapping.csv` can be found [in the .doc folder](https://github.com/BIAPT/awareness-perturbation-complexity-index/tree/master/.doc/wsas02_information) along with the helper script that generated it. 

| bp_location | egi_location | egi_nearest_1 | egi_nearest_2 | egi_nearest_3 |
| :---------: | :----------: | :-----------: | :-----------: | :-----------: |

