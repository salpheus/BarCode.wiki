This is a how-to/why-i-did/wtf/references guide to the MegaStratBuilder code (MSB). Caveat, I wrote this code when I began learning to use Python so it's not most efficient but THAT'S OKAY because if it ain't broke... 

It is called MSB because it is MEGA but there are a couple of key components:-

The main draw of this code is that it houses the components to interpret cross-stream and down stream sections, you just have to declare it. This code works by importing the full grids from NAYS2DH as a NumPy array and pulling out the model results for a specified location. It basically functions in 3 parts:
1. Data import
2. Plotting
3. Exports and some preliminary statistics
