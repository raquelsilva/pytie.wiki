PyTie has 26 functions. Below you find a list of the functions and a short description.

    pytie.int_data

Reads one or more .las files and integrates them if they are in different files and/or columns. It is necessary to check if the description of your log is unique in the file. Otherwise, it is necessary to add some information to make it unique. In the las_file parameter add your file(s). In the N-files, attribute a number of files imported. DT_id is the name used to identify the sonic log. RHOB_id is the name used to identify the density log. Depth_id is the name used to identify the depth index.

    pytie.fill_gaps

Fills gaps in the depth index for DT and/or RHOB logs.

    pytie.fill_log

Fills the beginning and/or the end of the logs. 

    pytie.def rhob_fill_gardner

Fills missing data in the RHOB log based on the Gardner's equation. Reads RHOB, DT logs and parameters alfa and beta of the Gardner's equation. 

    pytie.DT_fill_gardner

Fills missing data in the DT log based on the Gardner's inverse equation. Gamma is the parameter of the equation.

    pytie.sea_water_vel

Predicts the velocity of the sea water based on the sea bottom depth.

    pytie.ext_line

Creates a line between the surface/sea surface and the first log registers.

    pytie.export_markers

This function exports the markers to a .txt file.

    pytie.moving_average

Filters the logs to remove spikes. Data is the DT or RHOB logs. Window_size is an odd number greater than 3. 

    pytie.despike_filter

Removes the spikes based on the results of the moving average function.

    pytie.calculate_vp

Calculates the velocity of the P wave in m/s based on the DT log.

    pytie.impedance

Calculates the acoustic impedance. Inputs: DT and RHOB logs.

    pytie.r_coef

Calculates the reflexion coefficients. Input: acoustic impedance.

    pytie.syn_seis

Creates the synthetic seismogram convolving the reflexion coefficients with a ricker wavelet. You can choose a frequency, a length and a time interval (dt).

    pytie.combo_plot1

Shows the results of the integrated logs with geological markers plotted on the logs, reflexion coefficients and synthetic seismogram.

    pytie.gain

Applies gain to the synthetic seismogram. You can choose the magnitude, the initial_depth, and a wavelet (length, dt, f).

    pytie.combo_plot2

Shows the comparison between the seismogram with and without gain plus the imagem of the seismic section.

    pytie.freq_corr

Changes the frequency of the synthetic seismogram to a lower frequency from a certain depth (depth_change). f, length and dt are the inputs for the wavelet.

    pytie.combo_plot3

Shows the comparison between the seismogram with and without change in frequency.

    pytie.time_depth

Creates the time-depth table. 

    pytie.export_table

Creates a .txt file with the name of the well as a prefix.

    pytie.export_logs

Exports the logs that were integrated and correted previously.

    pytie.export_synt

Exports a pseudo-log for the synthetic seismogram.

    pytie.resampling_data

This function upsamples digitized data.

    pytie.transform_aratu_sad69

This function transforms Aratu coordinates in SAD69 and creates a file with the well tracks of all wells imported.

    pytie.markers_tie

Returns the time-depth conversion for each marker.
    
