This is a how-to/why-i-did/wtf/references guide to the MegaStratBuilder code (MSB). Caveat, I wrote this code when I began learning to use Python so it's not most efficient but THAT'S OKAY because if it ain't broke... 

It is called MSB because it is MEGA but there are a couple of key components:-

The main draw of this code is that it houses the components to interpret cross-stream and down stream sections, you just have to declare it. This code works by importing the full grids from NAYS2DH as a NumPy array and pulling out the model results for a specified location. It basically functions in 3 parts:
1. Data import
2. Plotting
3. Exports and some preliminary statistics

*** 
### Data Import

MSB imports the converted array file from ConvertFiles.ipynb, this creates an array called `datamaster`. You must declate first whether you want to plot cross-sections or streamwise sections from the data using the flags 'XS' or 'DWN'. After this, there are a couple of inputs like the cross section location `iloc`, streamwise section location `jloc` (for this just use 0, wither its cross-stream or streamwise). 

Digression--I haven't quite figured out how to get other streamwise sections from the dataset but I think streamwise section in the model domain that is **always** within the channel should work (technically any value between -40 and 40, but I haven't had time to test this as of yet). 

After you declare the section you want, the code sorts and removes all of the other data from the `datamaster`. 

Now, because NAYS2DH uses a curvilinear grid with boundary-fitted co-ordinates, the gridding system vs x-y location indexing gets weird as the bank widens and narrows during the model run. To account for this, all of the bed data (topography, depth, shearstress etc) is projected onto an array that is number-of-timesteps long (axis = 0) x maximum-cross-section-width-during-the-model-run wide * `spacing`, e.g. if `datamaster` covers 500 timesteps, and the `iloc` section being build widens to a max width of 200m wide with a spacing = 1m, MSB will produce a 500 x 200 array of NaNs and at each timestep. In this way, all of the columns are positions along the cross-section, and for every timestep (axis = 0) MSB will infill this array of NaNs at the column index equivalent to the true XS-position (metres) in the grid, if it were in XY space and not grid space. Makes sense? After it does this, it will interpolate across all of the NaN values for each timestep to give us a 'denser' grid of more continuous data to work with. This is done for all desired output variables (typically shear stress, depth, flow velocity. 

The process for building streamwise sections is similar, except since the domain is so large, we must define a sub-reach over which we want to look at the streamwise sections. This is done by making a 2D mesh interpolation over the bed at every timestep, and can take a while to run. In my experience, anything that is <1000m long will run in a decent amount of time (couple of minutes for 400 timesteps). Then it does the same 1D interpolation thing as for the cross-sections. 

#### Creating age and erosion surfaces
MSB builds arrays of erosion and hiatal surfaces by user-set rules for erosion and hiatuses. There are three erosion/hiatal scenarios:
1. SCENARIO 1: Hiatus = any elevation change that is less than x cm
2. SCENARIO 2: Hiatus = any elevation change that is less than x % of the average elevation change
3. SCENARIO 3: Hiatus = any elevation change that is less than the xth percentile of change at the timestep

With this, the code searches the bed elevation array below every each x-location at each timestep for elevations higher than (or meeting the erosion rules set) and replaces that elevation with the elevation at the current timestep. This is done for all timesteps. The model also creates arrays of only erosion, erosion and hiatal, and deposition surfaces (with only ero, ero-hiat or dep topography stored and NaNs otherwise).

***
### Plotting
You can plot a range of things, I'm not going to explain this here, it's general matplotlib plotting stuff. Have questions? Email me or add a comment. 

***
### Calculating other fun stuff

#### Pseudofacies

I calculate 'pseudofacies' in the model using bedform stability diagrams. In Chamberlin and Hajek (2019), they define upper and lower bar facies by some geometric features, the distribution of bedforms seen in each. Upper bar facies are characterised by generally low shear stress stable bedforms--lower-stage plane beds, ripples, and lower bar facies as high-shear stress stable bedforms--dunes, upper stage plane beds. 

Using the bedform stability diagrams of Van Rijn and Van Gelder (1993), MSB computes the mobility parameter `mmp` across the model stratigraphy using the local flow depth and velocity conditions for each point along the bed, at each timestep. The `mmp` is then binned using the Van Rijn and Van Gelder (1993) bins for no movement, lower stage plane bedding, dunes, and upper stage plane bedding defined for the specific model grain size.

#### Wheeler Diagrams
MSB also produces Wheeler diagrams for the sections. This is done for each depositional package (currently at the resolution of the `datamaster` but can be expanded if desired). These Wheelers can be viewed in time, or elevation change (and probably other things too if you want). 

#### Package Statistics
The depositional packages can also be used to get statistics that give more detail about how the bed and bars develop (growth trajectory, hop length of packages of sediment, geometry etc). And there's heaps of other stuff too. 

#### Widening trends
There is some rough widening trend work that can be done in the section. To be able to run this part of the code you need to have run the [StratBuilder_buildchannelwidth.ipynb](https://github.com/salpheus/BarCode/blob/main/StratBuilder_buildchannelwidth.ipynb) to extract the channel width data. 

***
If you want to map bars and get more detailed statistics (in bulk), you have to use [BPick_fnl.ipynb](https://github.com/salpheus/BarCode/blob/main/BPick_fnl.ipynb)
