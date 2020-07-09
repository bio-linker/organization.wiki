## Date / Time 
9 May 2020 14:00 EST (Fri) 

video/voice @ https://ufl.zoom.us/j/9684605780

notes @ https://pad.carpentries.org/code-potluck

## Attendees 
Andrew, Katherine, Michael, Jorrit

## Agenda

1. Code share by Andrew, Katherine 
2. Brainstorm ways to visualize provenance data
3. Plan future work and followup session

## Notes

Andrew goes first!

GitHub link to Andrew and Katherine's code: https://github.com/JimmyFromRobotics/AcisVisualizer
- Andrew's branch: https://github.com/JimmyFromRobotics/AcisVisualizer/tree/Andrew-Frontend
- Katherine's branch: https://github.com/JimmyFromRobotics/AcisVisualizer/tree/kat-dev

Katherine asks virtual machine vs. dual boot (discussion follows)

Andrew uses the preston-amazon dataset to use cytoscape.js and react-js . 

Jorrit: how to visualize millions on node?

Katherine: have a back and next button for the user / when hitting back, incrementally load the next / . For the back-end use rdf-lib to page through the networks. Using python flask application . 

Andrew: right now dealing with 100s of nodes is pretty heavy already. I am processing all triple in the front-end .

Michael: a Javascript triple store and graph indexer: http://crubier.github.io/Hexastore/

Possible Audiences
* digital biodiversity datasets. 
* computer science - biology
* Dr. Fortes (audience of 1)

Challenge: 
* Save the (world) internet 
* Yet another example how to take over the world with python (
* visualize what preston outputs (can be a lot of data!, so we some way to index/chop it up/without losing anything ) <-- show all the things
* showing what are in the datasets (source urls + who's responsible) <-- showing some of the things 
* show what the data network look like, skipping over the datestamps, informedBy, hasVersion etc. 
* use colors to help show properties (e.g., link-out, link-in?) of the networks, it's nodes and their content. 
* timelapse visualisations (e.g., how did a particular part of the network change over time?)
* to see how datasets relate to each other (e.g., same host url, same content, similar content) 
* come up with ways to visualize complex information without overwhelming the user (and the programmer!) 

A recipe for making a "dish" -
1. a central question - what is the question that the visualization answers?
2. sketch a visualization using whatever means available (e.g, fingerpaint, pencil, photoshop)

Katherine goes first

### Speedy Dish (https://www.allrecipes.com/recipe/142074/spiedies/)

[[vis-workshop-resources/katherine-dish-1.jpg]]

Notes: Timelapse Visualization- video (subset of graph) 
Every time a new node appears we add this graph to timelapse with the timestamp of this new node.  (Select time for the timelapse).  Play button for from day started to relevant days (showing range of days for prohibitively large graphs (perhaps by month, for example)).  

Relevant days => days in which a change to the graph was made.  

Event based (not time based).  

Summary: Play bututon which on important events this reveals some change to the graph.  (Limit to # of nodes; example: 128).  

Andrew goes next!

### "Yummy" Dish

Andrew - Graph relating to "chopping up data without losing anything". Maybe for each node, create a graph out of everything within X hops of a node. Only need to show the subgraph for a node instead of showing the whole graph (or if the graph created isn't large enough, only then go and get necessary other smaller node subgraphs).

Michael goes next!

### "Milking the Cow for Ideas" Dish

(Jorrit takes notes on Michael) - showing the first line, and streaming through the log and how it traced back. E.g., 12:00 - first node shows up / 12:01 - an RSS feed shows up with a list of URLs + associated information / 12:02 - A URLs from RSS feed and associated / 12:03 we find the dataset from a url . The time progression shows why provenance is cool - it explains what a provenance file is. / 12:0x : a bunch of different URLs from a RSS feed and their attribution / .... another RSS feed with published dataset. Timelapse of activities leaving out some of the details and including only location, content and attribution related information. 

Jorrit goes next!

### Runny Dish

[[vis-workshop-resources/code_potluck_poelen_1_of_3.jpeg]]

timelapse using a sliding scale bar using line numbers (on a giant providence log)
Scale can go back and forth
Scale movements are reflected on the window
Colors of nodes denote properties of nodes (kind of content, file type) ex EML, URL

Katherine goes next!

### Nova Dish

[[vis-workshop-resources/katherine-dish-2.jpg]]

Sort nodes, so depending on how the user sorts they get different things.  So, maybe give pages (1-x).  Option to limit to # nodes on screen.  List of nodes all related by the one filter.  Limited view of nodes connected to chosen node.  

Andrew goes next!

### Zero Carb Dish

Which is the bigger challenge? Memory/disk space or processing time?
If we don't want to store anything anywhere, we can go through the data stream every time new data is needed, but if the user wants to skip some information, we can show nodes that are connected to some node (look one node out) instead of said node (we don't want to see it!)

If we don't want to see intermediate nodes, we can remove them and insert temporary connections between the removed node's parents and children to fill the gap

Michael goes next! (see https://cataas.com/)

### Leafy Greens Dish

(Jorrit is taking notes) - how how "alive" a network is : e.g., look at GBIF data network - root of the graph "gbif.org" - starting from the root, we find different domain names (cats.org, cows.com, birds.org) / and related leaves are datasets versions (e.g., hash) and their origin (urls/ cats.org/siamese.zip) with "green" indicating that they are alive. Cats.org is healthy, because all leaves are green. Cows.com is not doing well, some of the leaves are "greyed" out . Historically, we kept version. Birds.edu is offline all together . Grey vs. green : result of most recent query. 

Jorrit goes next! (theres a fire department)

### Waffle Dish

[[vis-workshop-resources/code_potluck_poelen_2_of_3.jpeg]]

how are urls tracked and how they changed? Shown by a square grid. Each square represents a url. Sorted by domain name. Giant grid of thousands of blocks. Colors indicate number of changes per visit (by fill color) The border colors/width indicate total number of visits and how often it is included in search. Content associated with urls as blocks instead and color by number of urls associated with them. No sorting because urls/content is suspected to be random. Each block is related to url or content id'd by a hash. Hovering over reveals more info. 

Katherine goes next!

### 100% Spice Dish (0 calories)

[[vis-workshop-resources/katherine-dish-3.jpg]]

Pop up with information of node if hovered over instead of storing on node, and then more infomration if clicked than if hovered over.  Select node to get more information.  See more nodes that have relationship with node clicked on within the popup.  Scroll bar if a lot of information within popup.  

Andrew goes next!

### The Final Dish

V2 has its own graph (a map of graphs), so we can join V1 and V2s graphs and look at just that combined graph, rather than looking at whole graph. Can combine lots of little graphs to get a view of a local area, without getting too big. A query cache!

Time lapse with fading out instead of instantly disappearing, showing "age" as well as current state

Michael goes next!

### Smelly Empty Brown Paper Lunch Bag (0 calories)

(Jorrit takes notes) Things happening at the dataset level, at the URL level. Two more organizational levels: record level and publisher/institution levels (e.g., who's providing the data). Now. 

Katherine suggests to have "tabs" to select different levels (e.g., datasets, publisher, records). A graph visualizing a clustered by institutions. Clicking the different tabs would change the clustering. Choosing the weights for the springs to organize/ cluster the nodes. (Katherine: sound effects!)

Jorrit goes next!

### Farm Fresh Organic Cereal with Frosted Granola Clusters (1800 calories)

[[vis-workshop-resources/code_potluck_poelen_3_of_3.jpeg]]

Using clusters (nodes in them) because of their shared connections they will summarize a big network and show only interesting/related nodes within that cluster. Select how to group clusters by clicking bins by an algorithm that chops up data into fingerprints based on content into bins. Bins are ordered by related complexes. Bin examples: fingerprint of a dataset you're interested in that are organized by related content and restricted by bounds. More sliders based on similarities for bins. Used a lot in text searches. (see https://github.com/bio-linker/organization/wiki/TLSH-Example) . 

Michael - how to take out the left overs? how to record and remember our potluck? Ways to remember potlucks? Take a picture? Don't keep the food for too long. 

Andrew - Food is the ideas and we'd like eat the food to turn it into energy. Energy : something we can use. 

Michael - Don't we need time to digest. Food -> ideas, digestions need to happen first, before it turns into energy. 

Katherine: then we need to sleep off of the food we are not going to use. Leftovers are in the fridge, (Jorrit) make sure not too many insects will get into the left overs as we serve it to others. Exclude donut holes from the potluck. 

Jorrit:options on what to do next:

1. nothing
2. something 
    * a. we code like crazy and never talk to each other again
    * b. we think about it a little more and reconvene next week
    * c. we switch majors to Chemistry. 
    * d. read up a little on visualization and search techniques (e.g., cytoscape demos, triple stores, n3.js; d3.js is for interactive visualizations) 
    * e. switch majors to EE or CE (electrical engineering or computer engineering)
    * f. create a cookbook with all the recipies that we came up with (Andrew: documentation) (except it's poorly put together because we forgot the strings and glue)
3. everything is awesome! with a side of leftovers from the potluck, but since we are doing 2c that mitigates everthing else in 2

Michael's choices: 2f (propose to put it in our EAGER wiki), 2d, 2b 
Katherine's: 1 (classes will start next week), I might be able to code / present (optional 2aa) 
Andrew's: 2b, 2d, 2f
Jorrit: 2b, 2d, ok to share photo's for 2f
