## Global Variables
* **AverageImage**: An array of height x width denoting the average pixel activity across the entire imaging session.
* **DeltaFoverF**: Fluorescence extracted value for each detected ROI
* **dDeltaFoverF**: Inferred spike value for each fluorescence trace. 
* **files**: name of the file loaded into CaImAn.
* **Image_Stack**: Array equivelent of the entire imageing file loaded
* **Noise_Power**: structure pointing to noise behavior of the image stack (see `sn` variable).
* **sn**: Noise trace over the entire imaging session. This is used for noise post=processing of fluorescence traces in `DeltaFoverF`.
* **num_images**: number of images in the imaging session
* **ROI**: cell array of total ROIs detect that denotes the pixel location of ROI boundaries.
* **ROIcentroid**: Computed center of ROI region. 
## Local Variables


## Struct Variables
* **ActivityCentroid**: Centroid of the total network
* **ActivityCentoidVariance**: Variance of the total network
* **bin**: bin size of the `vectorized` time window
* **calcium_avg**: Spike-triggered average of calcium data
* **cell_count**: number of ROIs
* **coactive_cells**: coactive index across the image session
* **Connected_ROI**: connectivity mapping format to use in `Gelphi`. 
* **corr**: Sorenson-dice correlation matrix 
* **corr_jaccard**: Jaccard correlation matrix
* **detected_spikes**: Number of spikes per imaging frame.
* **Event_shuffled**: Spatial shuffling of `Spikes`.
* **NumActiveNodes**: Detected nodes (cells) that create a branching edge.
* **NumEdges**: Number of edges connection nodes
* **NumNodes**: Total nuber of nodes. (Equal to `cell_count`).
* **shuff_corr**: Shuffled Sorenson-dice correlation map
* **shuffsim_index**: shuffled Cosine similarity index.
* **shuffvectorized**: shuffled vectorized index.
* **sim_index**: Correlation matrix for Cosine similarity index
* **SpatialCentroid**: Centroid of ROI location
* **SpatialCentroidVarience**: Variance of ROI location
* **Spikes**: Binary matrix of all spiking events during the imaging session
* **Spikes_shuffled**: Shuffled binary matrix
* **static_threshold**: Threshold set above the noise `sn`.
* **std_threshold**: standard deviation value set above the `static_threshold`
* **surrogate**: Number of shuffled iterations set. 
* **time**: Frame to second conversion
* **Total_shuffled**: Spatial-temporal shuffling using `surrogate`
* **vectorized**: Summed spiking inputs across a specified time window (`bin`).
