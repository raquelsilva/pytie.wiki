PyTie has 18 functions. Below you find a list of the functions and a short description.

    pytie.int_data(las_files, N_files, DT_id, RHOB_id, Depth_id)

Reads one or more .las files and integrate them if they are in different files and/or columns. It is necessary to check if the description of your log is unique in the file. Otherwise it is necessary to add some information to make it unique. In the las_file parameter add your file(s). In the N-files, attribute a number of files imported. DT_id is the name used to identify the sonic log. RHOB_id is the name used to identify the density log. Depth_id is the name used to identify the depth index.

    pytie.fill_gaps(DT, RHOB)

Fills gaps in the depth index for the DT and/or RHOB logs.

    pytie.fill_log(N_files, las_files, DT,RHOB)

Fills the beginning and/or the end of the logs. 

    pytie.def rhob_fill_gardner(RHOB, DT, alfa, beta)

Fills missing data in the RHOB log based on the Gardner's equation. Reads RHOB, DT logs and parameters alfa and beta of the Gardner's equation. 

    pytie.DT_fill_gardner(RHOB,DT, gamma)

Fills missing data in the DT log based on the Gardner's inverse equation. Gamma is the parameter of the equation.

    pytie.delete_NaN(DEPTH, DT, RHOB)

Deletes NaN values. This step is necessary if you plan to use SciKit-Learn functions.

    pytie.sea_water_vel(sea_bottom_depth)

Predicts the velocity of the sea water based on the sea bottom depth.

    pytie.ext_line(d_sediment, depth_source, ground_level, DEPTH, DT, RHOB, STEP)

Creates a line between the surface/sea surface and the first log registers.

    pytie.moving_average(data, window_size, DEPTH)

Filters the logs to remove spikes. Data is the DT or RHOB logs. Window_size is an odd number greater than 3. 

    pytie.impedance(DT,RHOB)

Calculates the acoustic impedance. Inputs: DT and RHOB logs.

    pytie.r_coef(I)

Calculates the reflexion coefficients. Input: acoustic impedance.

    pytie.syn_seis(R_coef, f, length, dt)

Creates the synthetic seismogram convolving the reflexion coefficients with a ricker wavelet. You can choose a frequency, a length and a time interval (dt).

    pytie.combo_plot1(top_depth,bottom_depth, title, depths_markers, markers, RHOB, DEPTH, DT, R_coef, seismogram)

Shows the results of the integrated logs with geological markers plotted on the logs, reflexion coefficients and synthetic seismogram.

    pytie.gain(mag, initial_depth, DEPTH, R_coef, length, dt, f)

Applies gain to the synthetic seismogram. You can choose the magnitude, the initial_depth, and a wavelet (length, dt, f).

    pytie.combo_plot2(top_depth,bottom_depth, title, depths_markers, markers, RHOB, DEPTH, DT, R_coef, seismogram, seismogram2, img_adr)

Shows the comparison between the seismogram with and without gain plus the imagem of the seismic section.

    pytie.freq_corr(f, depth_change, DEPTH, length, dt, gain)

Changes the frequency of the synthetic seismogram to a lower frequency from a certain depth (depth_change). f, length and dt are the inputs for the wavelet.

    pytie.combo_plot3(top_depth,bottom_depth, title, depths_markers, markers, RHOB, DEPTH, DT, R_coef, seismogram, seismogram2, seism_freq)

Shows the comparison between the seismogram with and without change in frequency.

    pytie.time_depth(DT, DEPTH, depth_source)

Creates the time-depth table. 

    
