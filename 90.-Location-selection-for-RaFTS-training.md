Preliminary assessments around learning curves indicated that approximately 300 locations may be needed to minimize the uncertainty of Random Forest algorithm predictions for some response variables (e.g. NNSE of a particular hydrologic formulation) [Litt et al, 2024](https://github.com/NOAA-OWP/OWP-Presentations/blob/main/AGU/AGU%202024/Poster%20Presentations/Litt_AGU24.pdf).


As a result, we undertook an assessment to down-select the approximately 1400 NGEN-CERF basins across CONUS to 300 _hydrologically diverse_ basins to most effectively train RaFTS. We did this by performing a clustering analysis into 100 different groups based on 
 1) climatic conditions
 2) RaFTS-predicted hydrologic process sensitivities, per the xSSA dataset by [Mai et 2022](https://www.nature.com/articles/s41467-022-28010-7)

From the 100 clustered groups across CONUS, we sub-selected basins based on minimum and maximum watershed area, and then if more than 3 basins were in a cluster, we further random-sampled 1 or 2 more locations. Please reach out to Guy Litt & Lauren Bolotin (guy.litt@noaa.gov, lauren.bolotin@noaa.gov) if you would like to know more details about this methodology.

