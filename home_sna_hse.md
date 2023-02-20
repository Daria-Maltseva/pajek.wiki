# Homework 1. Basic network analysis with Pajek 

From Pajek [datasets](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:data:index) choose any one-mode network of a size less then 1000 nodes and do the following: 

**0. Sign in [here](https://disk.yandex.ru/i/OreOWjd6kguDXw) which network you have chosen**. Be sure it has not already been chosen by someone else. 

**I. Conduct an analysis**: 
1. Compute basic network information (description) about this network (number of nodes, links (arcs, edges), multiple lines, loops), make the needed transformation of this network (remove loops, multiple lines, reverse arcs to edges - if needed). 
2. Compute global network properties that make sense for this network (at least 2 that we studied in class) 
3. Compute local network properties that make sense for this network (at least 2 types of centrality we studied in class) 
4. Extract important parts of the network (via link cut, islands approach and at least one other approach we studied in class) 
> For 1-4: Expalain your choice of properties that you computed. 
5. Vizualize network in a nice way 
6. Describe the results you got (with not less than 500 words) 

**II. Prepare the report in word or pdf format.** 
Be sure that you wrote explicitly which network you have chosen and included a link to it into your report. 

**III. Send the file via email** to [dmaltseva@hse.ru](dmaltseva@hse.ru) till February 16, 23.59.    

**Conditions:** 
1) This is an individual work. Please be sure you are not using the same network as someone else. 
2) Grading: 
* For the tasks 1-4, you are getting 1.5 points (6 in total);
* For the tasks 5-6, you are getting 2 points (4 in total); 
* The total grade is equal to 10. 

# Homework 2. Blockmodeling with Pajek 

Use the same network that you have chosen for your HW#1. Use the three possible approaches for the blocks identification in your network, as we have done in class: 
1. Visualize yor network as a matrix
2. Use indirect approach to find clusters in your network and create a blockmodel, vizualize it 
3. Use direct approach to find clusters in your network and create a blockmodel, vizualize it 
4. Make a report explaining what you did and what results you got. Be sure to include the blockmodels visualizations to the report. 

**Conditions:** 
1) This is an individual work. Please be sure you are not using the same network as someone else. 
2) Grading: 
* For the tasks 1, you are getting 2 points;
* For the tasks 2-3, you are getting 3 points (6 in total); 
* For the written report and detailed explanations, you are getting 2 points; 
* The total grade is equal to 10. 

**Hints:**
* You might want to reduce your network to the subnetwork of the "doable" size.    
* You might want to binarize and transform your network (remember, we use different indices for (in)direct / (un)weighted networks in inderct approach).
* You can choose another network if you have some problems with the one from HW#1.     
