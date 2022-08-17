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

Now, because NAYS2DH uses a curvilinear grid with boundary-fitted co-ordinates, the gridding system vs x-y location indexing gets weird as the bank widens and narrows during the model run. To account for this, all of the bed data (topography, depth, shearstress etc) is projected onto an array that is number-of-timesteps long (axis = 0) x maximum-cross-section-width-during-the-model-run wide * `spacing`, e.g. if `datamaster` covers 500 timesteps, and the `iloc` section being build widens to a max width of 200m wide with a spacing = 1m, MSB will produce a 500 x 200 array of NaNs and at each timestep. In this way, all of the columns are positions along the cross-section, and for every timestep (axis = 0) MSB will infill this array of NaNs at the column index equivalent to the true XS-position (metres) in the grid, if it were in XY space and not grid space. Makes sense?