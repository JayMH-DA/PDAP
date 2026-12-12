# Methods 
The tools I used for doing my analysis and creating my maps were a combination of Microsoft Powerpoint and Excel. 


### Convex Map
I first retrieved the floor plan for the main floor of MacOdrum Library from their [website](https://library.carleton.ca/building/floor-2). I then opened the image in Powerpoint to create a convex map. Due to the mostly open floorplan, I had to segment the spaces into the largest and least amount of convex spaces. To do this I overlayed the shapes on the original floorplan, following the rule that all spaces must allow for visibility of all points from every point. I also made some assumptions:
- exclude grey areas of the original floorplan marked as staff only spaces
- use the main entrance as our base node
- exclude emergency exits 
- stairwells and elevators are their own nodes

![image](libraryfloor_convexmap.jpg)

I then numbered the spaces (nodes) I created, beginning with the space closest to the base node (⊕).

### J-graph
On another slide, I created a J-graph based on the numbered convex map. Using the main entrance as my base node, I linked nodes by shortest possible pathways. 
![image](jgraph.png)

### Excel RA Calculation and Bar Chart

In excel I created a data table of the number of steps between all the different nodes. I did this using the J-graph to count the steps of the shortest possible pathways between nodes. Then I input the formulas into excel to calculate total steps, mean depth (MD), relative asymmetry (RA) and real relative symmetry (RRA).

[Data Table: RA of MacOdrum main floor](RA_table.csv)

Formulas all drawn from Deblauwe and Asami et al. referenced on [Sources](sources.md) page:

![image](Formulae.png)

I was most interested in the RA because it indicates how integrated or isolated a space is in the floor plan. RA values are between zero and one, where the closer to zero the value is the more integrated the space is. The more integrated a space is, the more likely it is to be high traffic and therefore busy. I did not use RRA in my analysis because this measurement is not needed for a single level floorplan, rather it would be used to compare buildings of different size.

Using the results of the RA calculations, I created a bar chart to visualize integration levels. I chose to split my data equally three ways and use shades of red to indicate the level of integration of a space. Darker red spaces are more central whereas more peripheral spaces are lighter. 

![image](barchart_RAforConvexSpaces.png)
![image](HeatMapLegend.png)


### RA Map

![image](libraryfloor_convexmapRA1.jpg)
In Powerpoint, I used the bar chart to colour code a new version of my numbered convex map, using the same ranges and colours from the bar chart. This visual began to reveal a path of potential high traffic and busyness through the floorplan.

### Playful Mapping of Personal Experience of Light Levels
For mapping the light levels in the library, I took a printed version of my convex map to the library and walked around the space, noting my experience of the light levels in each space (excluding the men’s bathroom which I left off this second map). I categorized spaces into three categories to make it visually comparable to the RA map. I then colour-coded a new version of my numbered convex map in Powerpoint using purple for least bright and most comfortable spaces, grey for medium light and slight discomfort, and gold for brightest spaces with greatest visual discomfort. 

![image](libraryfloor_lighting.jpg)
![image](LightIntensityLegend.png)

#### Website Navigation
[Introduction](index.md) | Methods | [Results](results.md) | [Sources](sources.md)
