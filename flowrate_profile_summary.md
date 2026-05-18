# Flowrate Profile Summary
## Data Preparation
In `input_data_preparation.ipynb`:
### Converting sbr file (txt file) to python object 
The sbr file (after converting .sbr to .txt) is fed into `read_and_save_batches_to_parquet` function that uses `write_batch_to_parquet` , which will:
- Skip the metadata (first 24 lines)
- Identify simulation number where the line contains 'Sim Nr'
- Collect 10 simulation result and append it per batch
- Clean, standarize and save a header to be used for all simulation data
- Save the output as `os.path.join(output_dir, f"batch_{batch_number}.parquet")`

Input output:\
input data: `file_path = 'input_data/SURF-Compact_Well-FL-Capacity_fl-riser in series 280 sim 500.txt'`
output data: `input_data/280` or `input_data/246`\
save file name: `batch_[batch id]_[production profile id].parquet`


### Format data type for time and well flowrate
Apply `format_all_parquet_files_in_directory` function to all parquet file in directory (`os.path.join(output_dir, f"batch_{batch_number}.parquet")`), this function aplly `df_formating` function that:
- Scale the time based on scaling factor calculated from the sbr time end of 20.00000 and start and end input date
- format the time to datetime object calculate the distance as timedelta object
- Identify `well_id` using regex pattern "Wx_DCy"

The function overwrite the result to the input data:\
input folder: `input_data/280` or `input_data/246`\
output folder: `input_data/280` or `input_data/246`\
save file name: `batch_[batch id]_[production profile id].parquet`  

### Compressed the timestamps of input data
From `compress_timestamps.py` located in functions folder, apply `process_compress_all_batches` function to reduce the timestamps record by keeping only the first and last timestamps for consecutive periods with stable flowrate values hence it keeps the flowrate shape and transition.\
input folder: `input_data/280` or `input_data/246`\
output folder: `outputs/280/compressed` or `outputs/246/compressed`\
save file name: `os.path.join(output_folder, f"compressed_batch_{batch_number}_{well_name}.parquet")`


## Flowrate Profiling
In `flowrate_profile_280.ipynb` or `flowrate_profile_264.ipynb`:
### Precompute max flowrate per well and bins numbers per well
#### Max flowrate per well
From `flowrate_profile_function.py` located in functions folder, apply `precompute_max_flowrate`\
It scans all batch parquet files (either compressed one or original one), it returns `os.path.join(pkl_save_location, f'max_flowrate_per_well_{data_id}.pkl')`
#### Predetermine flowrate bins per well
From `flowrate_profile_function.py` located in functions folder, apply `generate_dynamic_bins`
it requires `max_flowrate_per_well` (dict) and save the results as `os.path.join(pkl_save_location, f'bins_labels_{data_id}.pkl')`


### Get the flowrate profile per well
From `flowrate_profile_function.py` located in functions folder, apply `process_all_wells` function that processes `flowrate_profiling_per_well` function to all wells.   
1. it requires:
    - well id
    - batch folder: The location of `(f'compressed_batch_*_{well_id}.parquet')` or `outputs/280/compressed` or `outputs/246/compressed`\ 
    - output folder: The location to save the result `os.path.join('outputs', '280', 'flowrate_stat')`
    - prod id (280 or 264)
    - bins per well: precompute bins per well based on max flowrate per well `os.path.join('outputs', '280', 'flowrate_stat', 'bins_labels_max_flowrate', 'bins_labels_280.pkl')`
2. it runs `calculate_flowrate_durations` and `group_durations_by_bins` functions internally
3. it returns:
    - `flowrate_profile_final_{well_id}_{prod_id}.pkl`: Final aggregated flowrate profile.
    - `binned_durations_final_{well_id}_{prod_id}.pkl`: Final aggregated binned durations.
    - log_path: `flowrate_profile_final_{well_id}_{prod_id}.log`, a log file containing detailed flowrate profiling information. 

#### The output files sequence
binned_duration_batch_[batch_no]_[well_id]_[data_id].pkl --> binned_duration_final_[well_id]_[data_id].pkl
where? flowrate_profile_batch_[batch_no]_[well_id]_[data_id].pkl and .log
Accompanied by: debug_group_durations_[well_id]_[data_id].log


## visualizations list
1. 1 well 1 simulation 1 product data
2. 1 well 1 batch file (10 simulation data) 1 product data, subplot scrollable (2x5)
3. 1 well 1 sim 1 compressed timestamps

