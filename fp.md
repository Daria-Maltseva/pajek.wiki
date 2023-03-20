# Final project 

### Data description 
In your folder, you will find the data - descriptions of articles ifron journals indexed in WoS on the topic of mixed-methods research. The descriptions were collected by the search query: 

`You searched for: TOPIC: ("mixed methods") OR TOPIC: ("mixed-methods") OR TOPIC: ("mixed research") OR TOPIC: ("mixed methodology") OR TOPIC: ("mixed-methodology")`
`Refined by: [excluding] WEB OF SCIENCE CATEGORIES: ( COMPUTER SCIENCE ARTIFICIAL INTELLIGENCE OR COMPUTER SCIENCE CYBERNETICS OR COMPUTER SCIENCE INFORMATION SYSTEMS OR COMPUTER SCIENCE INTERDISCIPLINARY APPLICATIONS OR COMPUTER SCIENCE SOFTWARE ENGINEERING OR COMPUTER SCIENCE THEORY METHODS OR MATHEMATICS OR MATHEMATICS APPLIED OR MATHEMATICS INTERDISCIPLINARY APPLICATIONS OR ENGINEERING CIVIL OR ENGINEERING ELECTRICAL ELECTRONIC OR ENGINEERING ENVIRONMENTAL OR ENGINEERING INDUSTRIAL OR ENGINEERING MULTIDISCIPLINARY )`
`Timespan: All years. Indexes: SCI-EXPANDED, SSCI, A&HCI, CPCI-S, CPCI-SSH, BKCI-S, BKCI-SSH, ESCI. `

Then the most cited papers were added manually.    
The data is up to August, 2022.       
The total amount of papers is **48 141 full descriptions (hits)**. We will work with the networks consisted of hits publications (only for Citation network, there are _cited only_ pepers included, which are cut accourding to some threshold level -- only papers with 3 and more citations are included).           

### The files 
* Excel file `titles.xls` for hits (you can search for the full description of the titles there)     

**Use the following network for citation network analysis (main path, key routes):**     
* 1-mode network on citations between works `CiteB.net`       
`B` in this network title means "bounded", i.e. only the hits and the pepers cited 3 times and more are left.      

**Use the following networks for multiplication (co-authorship, co-occuerence, journals citation networks):**      
* 1-mode network on citations between works `CiteR.net`       
* 2-mode networks of works and keywords `WKr.net`, works and authors `WAr.net`, and works and journals `WJr.net`       
`R` and `r` in network titles mean "reduced", i.e. only the hits are left.       

### Your task 
1. Make a group up to 6 people (I expect to have 4 groups) 
2. Choose and construct your network (one for the group): 
* Group 1: Citation between works based on `Cite.net` 
* Group 2: Co-authorship network based on `WA.net` (consider fractional approach) 
* Group 3: Co-occurence network of `WK.net` (consider fractional approach) 
* Group 4: Citation between journals based on `WJ.net` and `Cite.net` 
3. Implement analysis of your network: 
* Show the top units in the constructed networks (top cited papers, top authors, most used keywords, journals with many papers) 
* From the constructed networks, extract meaningfull subnetworks via different algorythms 
* Make the visualizations of subnetworks 
* Make explanations of the results taking into account the field of your study 
* Present the results in class 
> Be sure that your specify the input of each member of your group. 

### Grading conditions 
1. The grade is given for the project. 
2. The grade is constructed by:  
* Network creation - 2 points
* Extraction of the top units - 1 point    
* Extraction of subnetworks - 2 points 
* Visualizations of subnetworks - 2 points 
* Explanation of the results - 2 points 
* Presentation of the results in class - 1 point 
3. The final project is 0.25 of your final grade. 