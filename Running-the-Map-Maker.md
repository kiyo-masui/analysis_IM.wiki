# Running the Map Maker

## Typical Pre-Map Maker Pipeline Stages
Prior to running the map maker, we need to get the time stream data ready for map making.

### First Run Map Maker
The first part of this prep work is to rebin the data in time. This rebinning is done on the data prior to transferring it off the NRAO computers in order to make the data volume a bit more manageable.

Next, the data is flagged for RFI (and has the cal-on - cal-off calibration step applied). This is done using the flag_data module.

Next, the data is rebinned in frequency using the rebin module. Typical rebinning is 16 frequency bins combined to get a total number of frequencies = 256.

Next, the flux calibration is applied using the flux_diff_gain_cal module. The data is now in (XX, XY, YX, YY) polarization, with both the cal-on and cal-off data present. 

Next, the data is rotated to intensity (I) or full stokes (I,Q,U,V) polarization using the rotate_pol module. During this step, we also take the average of the cal-on and cal-off data.

If you are doing a special type of map (eg higher/lower frequency resolution), you can also run additional rebinning in time or frequency, or run the band_split/band_stop modules (which change the frequencies being used in the map making). 

### Between First and Sub Map Run Map Maker

After running the first round of map making on the full set of time stream data, but before making the second round of sub maps (in time); there are a couple of time stream stages that have to be run.

If you want to subtract the mean map signal from the time stream data during the map making you have to run the correlate_map and subtract_map_data modules; plus the reflag module to flag anything that the comparison makes stand out.

Regardless of whether or not you run the subtraction, you also need to run the measure_noise module prior to making sub-maps. 

## Map Maker Parameters
There are two parts of the map-maker: dirty_map and clean_map

Dirty map is always run first, and also calculates the noise inverse for the map. The dirty map parameters are listed below, along with some typical values for them.

dm_input_root = #Output path for the last pre map making stage, usually the rotation to I,Q,U,V polarization. 
dm_file_middles = file_middles #List of the file names for all the time stream data files to use in the map maker.
dm_input_end = '.fits'
dm_output_root = #Output path for your maps
dm_scans = () #time stream data files typically only have 1 scan
dm_IFs = () #This is not empty only if you have used the band_split module to split up the array into frequency bands. 
dm_polarizations = ('I','Q','U','V') # You can also set it to just one polarization eg ('I',) if you only want to make that map
dm_field_centre = map_centre # Position in RA and DEC for the center of the map
dm_pixel_spacing = map0_spacing # Width of each pixel in degrees
dm_map_shape = map0_shape #Number of RA, DEC pixels to include
dm_time_block = 'scan' #I've always just used 'scan', not sure what else this could be. 
dm_n_files_group = 10 #This is the number of files to process at a time. Keep the number low to not run into memory issues. 
dm_frequency_correlations = 'None' #This has other settings if you want to look at correlations between frequencies. 
dm_number_frequency_modes = 0 #This is the number of modes subtracted from the map
dm_noise_parameter_file = '' #This is a measured noise file calculated from a map. Usually left blank for the first stage map, but becomes the .shelve file made in the measure_noise step for the second stage maps. 
dm_deweight_time_mean = True #Have always kept as True
dm_deweight_time_slope = True #Have always kept as True
dm_interpolation = 'cubic' #Can be adjusted if you want a different interpolation mode, but have always just used cubic. 

After running the dirty_map, you move on to run the clean_map. There aren't as many parameters to worry about for the clean_map module, and they are defined below.

cm_input_root = dm_output_root #Need to know where to find the dirty_map and noise_inv files
cm_output_root = cm_input_root #Usually write the clean map in the same directory as the dirty map
cm_polarizations = ('I','Q','U','V') #Works the same as with the dirty map polarizations
cm_bands = (800,) #This is the center frequency for the dirty map (will be in the dirty map file name, is set by the dm_IFs, so can change if you limit your frequency band). 
cm_save_noise_diag = True #This saves the noise_diagonal in the same directory as the clean map.

## Running the Map Maker

## Parallel Map Making

## Sunnyvale Queue-ing 

## Scinet Queue-ing
