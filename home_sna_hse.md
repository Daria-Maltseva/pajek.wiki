# Homeworks

##  1. Basic network analysis of one-mode networks 
From [Pajek datasets](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:data:index) choose any **one-mode network** for your further work. 

**0. Sign in [here](https://docs.google.com/spreadsheets/d/1lfjEJepv1-wvOALngewNTF_JVgFVPGp4aZwZXGLD2mU/edit?usp=sharing) which network you have chosen**. Be sure it has not already been chosen by someone else. 

**I. Conduct an analysis**: 
1. Compute basic network characteristics (description) of this network (number of nodes, links (arcs, edges), multiple lines, loops, make the needed transformation of this network (remove loops, multiple lines, reverse arcs to edges - if needed). 
2. Compute global network properties that make sense for this network (at least 3 that we studied in class). 
3. Compute local / individual network properties that make sense for this network (at least 2 types of centrality we studied in class) '
> For 1-3: Expalain your choice of properties that you computed. 
4. Visualize network in a nice way, with a layout, different colors and sizes, save it as a .svg file.
5. Write a report, describe the results you got (with not less than 500 words), include you picture into report. 

**II. Prepare the report in word or pdf format.** 
Be sure that you wrote explicitly which network you have chosen and included a link to it into your report. 

**III. Send the file via email** to [dmaltseva@hse.ru](dmaltseva@hse.ru) till February 25, 23.59.    

**Conditions:** 
1) This is an individual work. Please be sure you are not using the same network as someone else. 
2) Grading: 
* For each of the tasks 1-5, you are getting 2 points. 
* The total grade is equal to 10. 
* Every day you miss a deadline you get a -1 point until you accumulate 10. 

## Homework 2. Advanced analysis of two-mode networks  

From [Pajek datasets](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:data:index) choose any **two-mode network** for your further work. 

**0. Sign in [here](https://docs.google.com/spreadsheets/d/1lfjEJepv1-wvOALngewNTF_JVgFVPGp4aZwZXGLD2mU/edit?usp=sharing) which network you have chosen**. Be sure it has not already been chosen by someone else. 

1. Compute basic network characteristics (description) of this network (number of nodes in both modes, links (arcs, edges), multiple lines, loops), make the needed transformation of this network (remove loops, multiple lines, reverse arcs to edges - if needed). 
UPD: You can also look at the indegrees and outdegrees for this network to see the top units in both sets (modes). 
2. Create a one-mode network out of this two-mode network, justify the choice of this network (one out of two possible), look at its basic network characteristics. 
3. Extract important parts of this one-mode network (via link cut, islands approach, components, clusters, or other approach we studied in class - not less than two). 
UPD: You can also make some subgroups extraction from an original 2-mode network (via hubs and authorities approach, 4-rings, 2-mode cores).      
4. Use indirect approach to find clusters in your network and create a blockmodel, vizualize and explain the results.  

**II. Prepare the report in word or pdf format.** 
Be sure that you wrote explicitly which network you have chosen and included a link to it into your report, and included visualizations and blockmodels. Please make separate part with conclusions on the analysis done. 

**III. Send the file via email** to [dmaltseva@hse.ru](dmaltseva@hse.ru) till March 13, 23.59.
Be sure to include visualizations and blockmodels to the report. 

**Conditions:** 
1) This is an individual work. Please be sure you are not using the same network as someone else. 
2) Grading: 
* For the tasks 1, you are getting 1 points;
* For the tasks 2-3, you are getting 2 points, 4 in total;
* For the task 4, you are getting 3 points; 
* For the written report and detailed explanations, you are getting 2 points; 
* The total grade is equal to 10. 
* Every day you miss a deadline you get a -1 point until you accumulate 10. 

**Hints:**
* You might need to reduce your network to the subnetwork of the "doable" size.    
* You might need to binarize and transform your network (remember, we use different indices for (in)direct / (un)weighted networks in indirect approach to blockmodeling).
