Welcome to the Mediaviz wiki!

Key problems and decisions : 

# Visualization

* Fa2l does not work with directed graphs. So the graphs are being converted to directed via networkx for now.

* Networkx provides functions for drawing nodes,edges and labels with varying node size, node color and opacity for both nodes and edges. Using them the visualization can be improved to a high extent.The label overlap is being handled with the adjust-Text package. Label resizing based on node size has not been implemented yet. Instead of drawing all the labels that it's possible to draw the labels for a set of specific nodes has been verified. 

# Layout : 

* Layout is the key issue that's being addressed now. Fa2l can not prevent node overlapping completely. The suggested method for setting the scale goes like this : 

```
1- set the node size to what we like;
2- set the scale to 10;
3- run fa2l;
4- if any of the 20 top nodes are overlapping (within ( node_a_size + node_b_size ) / 2 of each other), increase the scale;
5- if any of the 20 top nodes are more than 10 pixels apart, decrease the scale;
6- repeat 4 - 6 until neither 4 or 5 are true.

For steps 4 and 5, use a binary search to narrow down on the correct scale.  
```

For setting the scale in fa2l automatically it's important to find out which of the top nodes are overlapping.To check which of the nodes are overlapping we check if the distance between the center of two nodes is less than the summation of their radius. But for the visualization networkx's built-in ```draw_networkx_nodes``` function uses matplotlib's ```scatter``` function which does not use the node sizes in the data units so it's not possible to use the sizes as radius.

Moreover the sizes are given in points and the markers that scatter function uses are basically squares with varying shapes. To handle that currently a custom function for drawing network nodes with matplotlib patches(patches are 
geometric objects that's attached to the figure) is implemented. This takes care of the issue of setting the size of the nodes based on data units.

