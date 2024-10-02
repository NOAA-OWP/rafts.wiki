Once the components are installed, you may run RaFTS by modifying the configuration files to your system and desired processing. The following configuration files need to be checked/modified when running all steps in RaFTS. Refer to the example configuration files hyperlinks below for more detailed descriptions of each item in the config file.

1. _**dataset config**_, e.g. [xssa_config.yaml](https://github.com/NOAA-OWP/formulation-selector/blob/main/scripts/eval_ingest/xssa/xssa_config.yaml)
   - Standardizes a new dataset into a common format using the `fsds_proc` package. 
   - The dataset config file describes where to find data, how to translate column names into standardized columns, how to save standardized data, how to name the dataset (_Must be unique!_) and additional metadata describing the data source.
   - The dataset config step only needs to happen when a new dataset describing hydrologic model metrics and/or hydrologic signatures is desired for training a model.
1. _**attribute config**_, e.g. [xssa_attr_config.yaml](https://github.com/NOAA-OWP/formulation-selector/blob/main/scripts/eval_ingest/xssa/xssa_attr_config.yaml)
   - The attribute config file describes the desired data sources for basin attribute data, and which attributes are desired (`attr_select`).
1. _**algorithm config**_, e.g. [xssa_algo_config.yaml](https://github.com/NOAA-OWP/formulation-selector/blob/main/scripts/eval_ingest/xssa/xssa_algo_config.yaml)
   - The algorithm config file describes which algorithms to train and the desired hyperparameter values, or ranges of hyperparameter values to consider. When ranges of parameter values are provided, the optimal parameter set is selected via a grid-search approach. 
   - The algorithm config file uses standardized representations of algorithm names (e.g. `rf` for random forest, `mlp` for multi-layer perceptron) that are recognized in the `fs_algo` package. 
1. _**prediction config**_, e.g. [xssa_pred_config.yaml](https://github.com/NOAA-OWP/formulation-selector/blob/main/scripts/eval_ingest/xssa/xssa_pred_config.yaml)
    - The prediction config file describes where to find prediction attribute data (`pred_file_in`), the desired algorithm response variables to predict(`algo_response_vars`), and the type of already-trained algorithms to use for prediction (`algo_type`).