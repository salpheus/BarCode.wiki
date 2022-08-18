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
***
### Extracting main (highest order) bounding surfaces 
For package-scale, automated analysis

The final component of MSB is a semi-automated component for extracting the main bounding surfaces, I had to make this bc the erosional surface array has NaNs at locations where there is no erosion or depositional hiatus so there isn't a 'complete' surface. 

(tl;dr) Skip to the 5th paragraph for the code logic, paragraphs 1-5 are sort of an amuse-bouche:

Okay, I spent a lot of time tinkering with different methods of picking out the most pervasive/prominent/erosive/longest non-depositional surfaces in the stratigraphy and it feels immensely complicated. I've tried multiple methods that are equally shitty, but some have their own advantages. 

In an ideal case, I'd be able to plot out entire, through-going and complete surfaces at each timestep that repesent the major bounding surfaces in the stratigraphy after the end of the entire model run. I have, to this date, never seen this done in a paper. The closest to this was the extracion of surfaces of erosion in Wietse Van de Lageweg's dissertation (Chapter 5, also published in 2014ish, its a sedimentology paper i think). Being able to pull out these surfaces is important becuse they most likely represent the best (quality and quantity) resolution of the internal evolution of the channel belt that we may be able to capture in the feld, so naturally, we would want to compare the model stratigraphy at this similar scale. 

The problem I'm having is that I only have piecemal locations of erosion and non-deposition that do not make complete surfaces on the plots, ergo I cannot create polygons (read: bar packages) to get various statistics from the model stratigraphy. No statistics == No thesis == Stuck in State College forever (only a little bit melodramatic here, if you are reading this and you are not Safiya, I apologise, unless you find this rant amusing. I hope you do. Sorry for the digression, anyway back to extracting the most prominent bar packges from the model stratigraphy...). In an ideal case I would be able to (and sorry this is essentially a figure so I am thinking like a graphic artist/GIS person here) plot all the piecemal erosion and hiatal surfaces on a plot that is technically 3D (x-y-time) as I plotted it using a for loop then flatten the plot onto only the x-y dimension, then I would have essentially a polyline (I think, idk what a polyline is tbh, but essentially I'd have a complex shape made up of multiple polygons..maybe I'll have a muiltipolygon idk) which I could transfer to another software package (maybe Petrel, Arc, Photoshop, ImageJ or something) and extract the dimesions and attributeds of the polygons, get my statistics and graduate (or publish, who know's what future Saf will do). There are two problems with this approach:

1. I do not know how to do that, and I worry that the exercise in figuring it out will literally take all of the power my two brain cells possess and take literally forever because I ain't no coder and have yet to find a comp scientist that can help with this problem in a *helpful* way. 
2. This mightn't even be beneficial because then we will have the same problem of assessing the universiality of image based statistical approaches to building statistics like this (re Ellen and Liz stick model avulsion problems with relating model space to field space) and all of my years of furious stack exchange searches will be a (comparative) waste
    
With this in mind, I am trying to adopt a vector-based, pseudo-statistical approach to figure put exactly which surfaces will statistically get preserved in outcrop (omfg I could literally write a paper on this but again I digress...). I've tried a couple ways to get this going in the cells that follow, using the array that stores the ages of all surfaces of the stratigraphy (ages_ero). This array accounts for resetting of the age of a deposit when it is eroded and also for when there is non-deposition (hiatus):

<u>Approach 1: </u> Non-normalised, high-frequency surfaces
In this method I plot the frequency of the ages of the aurfaces in the straitgraphy assuming that more pervasive and persistence surfaces will have higher frequencies. We want to then know what the distribution of frequencies looks like. Essentially we want the freuqncies that are the outliers, the things that are more frequent than anything else, these are, theoretially correspodent to erosion surfaces that rework the most stratigraphy or hiatal surfaces that receive no deposition for the longest time. When building the aes_ero matrix, these are the surfaces that get reset the most therefore should have an inordinately high frequency. I then create set of quantiles that we want (that in this case specify te degree of eworking/non-depositing at the surface), for this case I use the 75th, 80th, 85th and 90th. I plot the ages (read: timesteps) that correspond to those quantiles, and compare the resultant stratigraphy to that which is output when I plot the erohiatalsurfs only. This method is ok, however it doesn't cover some of the earlier surfaces since either (1) the 'area' that is available to be reworked at a time is much less than that available at a later time, say comparing erosion at timestep 25 having '25 x posnew' number of locations for erosion vs timestep 200 with '200 x posnew' locations to erode (assuming even deposition everyhere between those time maybe. I'm hoping you understand how this might be problematic. But somehow it kinda works, it seems like consistently, surfaces above the 85th ish percentile best for the erohistalsurf surfaces, which is interesting. 

<u>Approach 2: </u> Normalised, high-frequency surfaces
This is the same method as Approach 1 except I normalise the Frequency of ages in the ages_ero matrix to the area available for erosion at each timestep. Theoretically this would give us a more representative distribution of the most erosive surfaces but so far it just skewes the histogram to the left (aggressively) and almost all of the surfaces become insignificant (excl the initial surface and the final one)

<u>Approach 3: </u>Most continuous erosion surfaces
Here I found the count of the number of points of erosion/non-deposition at each timestep with the hypothesis that the surfaces that were the most pervasive and persistent were the ones that resampled the most stratigrahy therefore the count of non-nan elements in the array should be highest in the important surfaces (again using quantiles). There are a couple problems with this but the most significant is that erosion surfaces are not always the same age  so when you sum the non-nan elements it's not entirely an accurate representation and it isqute unlikely that a surface across the entire cross section is an erosion surface, meaning that we get alo the bits of the surface that are depositonal and that does not help in further defining the packages. 

These all suk, but I think Approach 1 is the best so far, at 85th percentile. I have to find the right way to normalise for Approach 2 because theoretically it should be the most ideal method of the 3. 

##### Update 25/01
I think the 50th quantile (median) using te corrected version of approach 2 (v2, new UP 25/01) is the best at pulling out the erosion surfaces most accurately with the least 'extra' surfaces that make the resolution finer than what we seee in the field. 

##### LOL JOKES 03/02
The previous statement was only true for like one cross section. The EH count approach (approach 3) seems to be effective-est for now