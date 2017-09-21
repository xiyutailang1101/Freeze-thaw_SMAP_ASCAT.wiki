Welcome to the Freeze-thaw_SMAP_ASCAT wiki!
# Data_process functions
## ascat_ang_norm()
Draw the angular dependencies for triplets observation (fore, mid and aft), periods range from DOY 0\~80 and 160\~250
# Pre_process of ASCAT and SMAP data (Point)
## Read_radar.radar_read_main()
Save SMAP L1C product corresponds to each station, as **SMAP_XXX_X_YYYYmmdd.h5**, XXX: site id, X: orbit, find this in _spt\_rs\_read.py_
## Read_radar.read_tb2txt()
Read data from **processed** SMAP L1C product for a time period, and saved in _.txt_ file, as **tb_XXX_X_YYYY**, the attributes depends on _keyword attribute_name_.
## Read_radar.getascat()
Read data from ASCAT data corresponds tp each station, as **ascat_YYYYmmdd_XXX.npy**, XXX: site id.
## spt_quick.ascat_point_plot()
Read data from **processed** ASCAT data for a time period, as **ascat_sXXX_YYYY.npy**
# Process of ASCAT and SMAP data (Alaska)
## Read_radar.read_ascat_alaska()
Read ascat 12.5 km backscatter for the region of Alaska, as **ascat_YYYY_alaska.npy**
## spt_quick.ascat_area_plot2()
Resample the daily alaska backscatter into fixed grid system
## test_def.read_alaska()
Read SMAP L1C into txt files