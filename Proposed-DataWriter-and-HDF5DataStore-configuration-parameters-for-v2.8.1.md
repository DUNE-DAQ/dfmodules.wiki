```
        {
            "data": {
                "data_storage_prescale": 1,
                "data_store_parameters": {
                    "directory_path": ".",
                    "disable_unique_filename_suffix": false,
                    "file_layout_parameters": {
                        "digits_for_trigger_number": 5,
                        "path_param_list": [
                            {
                                "detector_group_name": "TPC",
                                "detector_group_type": "TPC",
                                "digits_for_element_number": 2,
                                "digits_for_region_number": 3,
                                "element_name_prefix": "Link",
                                "region_name_prefix": "APA"
                            },
                            {
                                "detector_group_name": "PDS",
                                "detector_group_type": "PDS",
                                "digits_for_element_number": 2,
                                "digits_for_region_number": 3,
                                "element_name_prefix": "Element",
                                "region_name_prefix": "Region"
                            },
                            {
                                "detector_group_name": "Trigger",
                                "detector_group_type": "Trigger",
                                "digits_for_element_number": 2,
                                "digits_for_region_number": 3,
                                "element_name_prefix": "Element",
                                "region_name_prefix": "Region"
                            },
                            {
                                "detector_group_name": "TPC",
                                "detector_group_type": "TPC_TP",
                                "digits_for_element_number": 2,
                                "digits_for_region_number": 3,
                                "element_name_prefix": "Link",
                                "region_name_prefix": "TP_APA"
                            }
                        ],
                        "trigger_record_name_prefix": "TriggerRecord"
                    },
                    "filename_parameters": {
                        "digits_for_file_index": 4,
                        "digits_for_run_number": 6,
                        "file_index_prefix": "",
                        "overall_prefix": "hdf5wtest",
                        "run_number_prefix": "run"
                    },
                    "free_space_safety_factor_for_write": 5.0,
                    "max_file_size_bytes": 1073741824,
                    "mode": "all-per-file",
                    "name": "data_store",
                    "operational_environment": "hdf5wtest",
                    "type": "HDF5DataStore",
                    "version": 3
                },
                "initial_token_count": 0,
                "max_write_retry_time_usec": 1000000,
                "min_write_retry_time_usec": 1000,
                "write_retry_time_increase_factor": 2
            },
            "match": "datawriter"
        },
```