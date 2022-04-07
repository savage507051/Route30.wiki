The purpose of this user guide is to provide more detailed information on how to use Route30 in your own web app.

Author: George Adams, Southwest Research Institute® (SwRI®), (210) 522-4957, gadams@swri.org

# 1.0 Introduction
Route30 is a free and open-source software client-side routing library. The library generates close to optimal (or shortest path) routes through a series of points of interest (POIs). The generated route is constrained by user input where users can filter POIs, constrain the path to specific types of roadway segments, and limit the length of the optimal route. In addition to the routing library, a demo web app was developed to show how the library could be used.

## 1.1 Demo Web App
The demo web app is an historical walking tour in Castroville Texas. There are 30 POIs. The [README](https://github.com/savage507051/Route30/blob/main/README.md) file describes the web app and associated user interface screens. The demo web app can be accessed using the following QR code:

![Route30_QR](https://user-images.githubusercontent.com/76443534/159126640-fa3a9d6d-d21d-4d87-8db6-efef5c8d6f44.png)

## 1.2 Additional Information
Background on routing and more detailed information on Route30 is in the [Final Report](https://github.com/savage507051/Route30/blob/main/Final_Report/Final%20Report.pdf).

Route30 was presented at the 2022 Texas GIS Forum on March 9, 2022 in Austin, Texas. The presentation and associated speaker notes can be downloaded from: https://github.com/savage507051/Route30/tree/main/Presentation.

# 2.0 Design
The routing library is designed with two components: 1) a distance matrix component and 2) a route generation component. The distance matrix component takes a set of POIs and a street network (nodes and edges) as input. It finds the shortest path between every pair of POIs and outputs this information in the form of a distance matrix using the A-Star algorithm to find the shortest paths. The purpose of the route generation component is to generate a route that is close to optimal for a set of POIs. It takes a distance matrix and set of POIs as input and uses the simulated annealing algorithm to find a best solution and generate the route. These algorithms are described next.

Note that a route parameter is passed to both the distance matrix component and the route generation component. For the distance matrix component, this parameter specifies filters on edges. For the route generation component, the route parameter specifies POI filters and other parameters specific to the simulated annealing algorithm. The route parameter is described more fully in [Section 5.2](#52-generate-a-route).

<img src="https://user-images.githubusercontent.com/76443534/160296850-edcb6dca-3a6a-49e9-a305-fd00f1337a65.jpg" width="300" height="131"/><br>

## 2.1 A-Star Algorithm
There are two primary algorithms for finding the shortest path between POIs. One is Dijkstra’s algorithm and the other is the A-Star (or A*) algorithm. A-Star is a modification to Dijkstra’s algorithm. Whereas Dijkstra’s algorithm will search out equally from the source node, A-Star prioritizes its evaluation using a heuristic . It tries to identify the best next node for reaching the target. With its focused search, A-Star minimizes the number of calculations and can be faster than Dijkstra’s algorithm, and therefore it was selected for Route30. For additional insights on this algorithm, consult Dere, Esat, and Durdu (2018) who describe their use of the A-Star algorithm for transportation systems. Also, Swift (2017), Lester (2005), and Roy (2019) describe the A-Star algorithm with pseudocode or actual code.

## 2.2 Simulated Annealing Algorithm
The simulated annealing algorithm generates a close-to-optimal route from a distance matrix and set of POIs. The simulated annealing algorithm has its analogy in the field of metallurgy where metals are heated and then slow-cooled to relieve stresses. Similarly, this algorithm starts at a high pseudo temperature. An initial route is identified at random, then a series of transport or reversal processes are applied to that route while lowering the temperature. After each process is applied, the transformed route is evaluated to see if it has a shorter total distance. If so, that new route is kept. If not, the new route may or may not be kept depending on the temperature. As the temperature drops, fewer longer routes are accepted. The goal of this algorithm is to find a global minimum without getting stuck in a local minimum. Lojkine (2018), Jacobson (2013), Press et al. (1992), Schneider (2014), and Walker (2018) describe the simulated annealing approach in detail.

# 3.0 Configure Input Data Files
Three data files are needed for the library: a POI file and a street network consisting of a nodes and edges file. These files are described in the following sections.

## 3.1 POI File (poi.geojson)
This file is created from scratch. It has the following GeoJSON structure:

   <img src="https://user-images.githubusercontent.com/76443534/159997065-17dd06cd-f3fe-447d-9c98-b500ac944214.jpg" width="400" height="389"/>  

    Field definitions:
    1. id, String [required]: unique identifier
    2. name, String: POI name
    3. priority, Integer: Priority was intended to be used when limiting the length of a path. It is not used in this implementation
    4. popup, String: Text to be displayed in a popup
    5. criteria, StringList [required]: Filter criteria specified as a list of strings
    6. Year, Integer: The year the property was built
    7. Address, String: The address of the property

In this implementation, the poi.geojson file is used as input to the routing library. The only required fields for POIs in the routing library are the "id" field, the "criteria" field, and the geometry. The other fields are only used for the demo web app. Therefore, a different and shorter poi.geojson file could have been used for the routing library.  


## 3.2 Nodes file (nodes.geojson)
This file represents the intersections of a street network. This file was downloaded from Harvard Dataverse (Boeing, 2017) as a shapefile. It was edited using QGIS to add a barrier field and then saved in GeoJSON format. It has the following GeoJSON structure:

<img src="https://user-images.githubusercontent.com/76443534/159997749-8ed572fe-b6ca-4afb-b9e4-f26fb235a9cf.jpg" width="400" height="311"/> 

    Field definitions:
    1. id, String [required]: unique identifier
    2. barrier, Boolean [required]: specifies if someone is prevented from passing through the intersection

## 3.3 Edges file (edges.geojson)
This file represents the segments of a street network. This file was downloaded from Harvard Dataverse (Boeing, 2017) as a shapefile. It was edited using QGIS to reduce the number of fields and to add a criteria field and a barrier field and then saved in GeoJSON format. It has the following GeoJSON structure:

<img src="https://user-images.githubusercontent.com/76443534/159998293-39b6879d-38fc-43f2-96b0-42a014dde390.jpg" width="550" height="383"/>  

    Field definitions:
    1. id, String [required]: unique identifier
    2. from, String [required]: starting node (corresponds to a node in the nodes file)
    3. name, StringList: list of street names for this segment
    4. to, String [required]: ending node (corresponds to a node in the nodes file)
    5. length, Real (double) [required]: length of segment in meters
    6. criteria, StringList [required]: Filter criteria specified as a list of strings
    7. barrier, Boolean [required]: specifies if someone is prevented from traversing the segment


# 4.0 Generate a Route
The library returns a close-to-optimal route in GeoJSON format. It has the following Structure:  

<img src="https://user-images.githubusercontent.com/76443534/159999413-52abc001-966f-48ad-b9d7-8656195fa5cd.jpg" width="650" height="294"/>  

The optimal route is a GeoJSON formatted output string containing a MultiLineString feature with a distance property and path property. The distance property provides the optimal route's distance; the path property provides the sequence of POIs on the optimal route.  

In a future enhancement, individual paths will be included in this output as a feature collection within the properties.

# 5.0 Access the Library from a Web App

<!--<img align="right" src="https://user-images.githubusercontent.com/76443534/158708292-726bff91-0b06-412c-88e6-f60d3faf6d51.jpg" width="250" height="450"/>-->
<img src="https://user-images.githubusercontent.com/76443534/158708292-726bff91-0b06-412c-88e6-f60d3faf6d51.jpg" width="250" height="450"/>

There are only two commands (or calls) to the routing library.
1. First, the web app commands the library to initialize itself with parameters it supplies (Step 1 in the diagram above). The library responds by initializing (Step 2).

2. Second, the web app commands the library to generate a route while passing any user-specified filters or constraints (Step 3). The library responds with its generated best solution (Step 4).

The following sections describe these steps in more detail.

## 5.1 Initialize the Library

<img src="https://user-images.githubusercontent.com/76443534/158718902-7de8121d-214d-40af-a06b-fa9c76d384f5.jpg" width="500" height="288"/>

Step 1: The web app calls the first entry point, method R30LoadData, and passes the location of the three files: (POIs, Nodes, and Edges). All the entry points to the library are in the JavaScript file route30.js shown at the top of the list.

<img src="https://user-images.githubusercontent.com/76443534/158719389-fb4c10a1-26bf-4d0b-b21d-26e3b1c59df5.jpg" width="500" height="292"/>

Step 2: When the library executes the routine to initialize itself, it first imports the routing library components which are the four modules shown above. These four modules include the distance matrix component, the route generation component, and their associated algorithms.

<img src="https://user-images.githubusercontent.com/76443534/158719859-ac6df079-d3f2-4ae0-b33c-dfdaf3a17ad7.jpg" width="500" height="285"/>

Step 2 (continued): The library finishes initializing itself by reading the three data files.

## 5.2 Generate a Route

<img src="https://user-images.githubusercontent.com/76443534/158720338-57afa36d-bcca-4818-8cea-ac11fea189c9.jpg" width="500" height="291"/>

Step 3: When the user wants a route to be generated, the web app calls method R30Generate and passes a route parameter. This is the second entry point to the library.

<img src="https://user-images.githubusercontent.com/76443534/158720749-a46b81c2-a69a-45e8-96d5-6e579ed0af16.jpg" width="500" height="274"/>

Step 3 (continued): The route parameter is in this format. The first entry is the maximum distance and, in this case, constrains the route to 3.5 km. The second entry is the user’s starting position. Next are filters for POIs followed by filters on edges. And last are parameters specific to the simulated annealing algorithm. These parameters are as follows:

* maxDistance: The distance to constrain the route. In this case, the distance would be constrained to 3.5 km.
* userStart: The user's starting position.
* poiFilter: Filters on POIs. For the demo web app, if one or more of the elements shown here is left out, then POIs having that filter criteria will be left out. For example, if "church" is left out, then churches will be filtered out (i.e., not considered in the routing algorithm).
* edgeFilter: Filters on street segments (or edges). For the demo web app, street segments could be filtered out based on accessibility. An accessible street segment is one that is easier to walk on. So, for example, if only accessible street segments were wanted then "acc_no" could be left out.
* algorithm: Parameters specific to the simulated annealing algorithm. These parameters are in order [5.0, 0.9, 200, 500, and 150] corresponding to [initial pseudo temperature, temperature factor (i.e., factor used to reduce the temperature for the next iteration), number of temperature steps, maximum attempts, and maximum successes]. The last two parameters (maximum attempts and maximum successes) are used to tune the simulated annealing algorithm. In your own web app, you can use these values or modify them to suit your problem (See [Section 6.0](#60-perform-a-tuning-analysis)). 

<img src="https://user-images.githubusercontent.com/76443534/158931142-5018b4f6-fd1c-498c-bf88-f0d721ad2833.jpg" width="500" height="260"/>

Step 4: In the last step, the routing library responds by running the algorithms and returning its best solution in GeoJSON format. 

This generated route includes three items for display on a web app:

1. A total route distance in kilometers,
2. An ordered list of POIs to be visited,
3. And Third, a geometry specifying the line segments making up the generated route.

# 6.0 Perform a Tuning Analysis
Tuning the simulated annealing algorithm is the process of adjusting configuration parameters and measuring the algorithm’s performance. There are two configuration parameters used in the tuning analysis (i.e., maximum attempts and maximum successes), and they set the number of transport or reversal processes conducted at each temperature step. A tuning analysis was conducted in which the configuration parameters were set to 500 maximum attempts with 150 maximum successes. This section describes how these values were developed. In your own web app, you can use these values (i.e., 500 maximum attempts and 150 maximum successes) or modify them to suit your problem by performing a tuning analysis similar to the one described here. 

The maximum successes and maximum attempts are shown in the following flowchart. After a transport or reversal process completes, the algorithm checks to see how many new routes were accepted at that temperature. An accepted new route is a success. If there were enough successes, then the temperature is lowered, and the process is repeated. Otherwise, the algorithm checks to see if the limit on total attempts was reached. If so, the temperature may be lowered or possibly the end state has been reached. If all attempts have been tried and no better routes could be found, then the algorithm stops and returns the best solution.

<img src="https://user-images.githubusercontent.com/76443534/158932124-82087ff9-28b2-4adf-b9cc-305b97cba270.jpg" width="300" height="300"/>

To determine the values for the configuration parameters, several test scenarios were run, and the results were evaluated for each scenario. For each test scenario, 100 routes were generated, and for each route, 20 POIs were selected at random. The goal of the tuning analysis was to look for results where generated route distances did not appear to increase and for which the amount of time to run the algorithm showed a drop.

The tuning analysis was performed in two steps. First, the value for maximum attempts was determined. Afterwards, the value for maximum successes was determined. These two steps are described next.

## 6.1 Step 1: Set the Maximum Attempts Parameter
The first parameter tuned was the maximum attempts at each temperature. The maximum successes parameter was set equal to maximum attempts which effectively removes it from evaluation in this first step of the tuning analysis. The upper plot shows the change in generated route distance as maximum attempts is lowered from 2,000 down to 50. As shown in the upper plot, distance results are about the same up through Test E-0. Afterwards, distance begins to increase. As shown in the lower plot, reducing the configuration parameters from 2,000 attempts to 500 can lower the execution time for the algorithm from about 4 seconds to less than one second. So, in this first step of the analysis, Test E-0 was identified as having the best value for maximum attempts because distance results remained about the same (starting from Test A-0 and going through Test E-0), but the computation time showed a noticeable drop.

<img src="https://user-images.githubusercontent.com/76443534/159016166-782a339e-e60a-4958-b0fc-81649890240c.jpg" width="550" height="602"/><br>

## 6.2 Step 2: Set the Maximum Successes Parameter
With maximum attempts fixed at 500 from step one of the tuning analysis, the maximum successes parameter was lowered from 500 to 50. The upper plot shows little difference as the maximum successes parameter is lowered. Test E-7 was picked with maximum successes set to 150. This test case appeared to be the best choice because afterwards, Test E-8 shows the average distance increasing and Test E-9 shows a wider boxplot. In the lower plot, computation time shows a noticeable drop as maximum successes is lowered. Changing maximum successes from 500 (i.e., Test E-0) to 150 (i.e., Test E-7) results in a drop in average computation time from just over 800 msec to just under 600 msec.

<img src="https://user-images.githubusercontent.com/76443534/159016528-a4c2282f-0173-423b-838e-0a5b5b743e8c.jpg" width="550" height="603"/><br>


## 6.3 Access the Tuning Code in the Library
The R30Generate entry point in file route30.js can be used to perform a tuning analysis. Within method R30Generate, the parameter "tuning" can be set to true to perform a tuning analysis. 

<img src="https://user-images.githubusercontent.com/76443534/159018776-2e2caa9c-93d1-464b-90f9-b0e53c1ce752.jpg" width="250" height="73"/><br>

Then, within R30Generate the code can be modified to change the maximum attempts parameter, maximum successes parameter, or number of POIs within the loop_parameters variable. The following code is setup for a performance evaluation of 5, 10, 15, 20, 25, and 30 POIs. However, loop_parameters could be changed to instead include values for maximum attempts or maximum successes. If maximum attempts or maximum successes is being evaluated, then the "acceptable" parameter would also be changed to look at 20 POIs. These changes can be made by commenting out or uncommenting the lines of code that follow.

<img src="https://user-images.githubusercontent.com/76443534/159026716-7e1fef3e-953c-40c1-a8e3-0e71b7ab67a6.jpg" width="600" height="324"/><br>

# 7.0 References
Boeing, G. (2017). *U.S. Street Network Shapefiles, Node/Edge Lists, and GraphML Files.* https://doi.org/10.7910/DVN/CUWWYJ, Harvard Dataverse, V2. 

Dere, Esat & Durdu, Akif. (2018). Usage of the A* Algorithm to Find the Shortest Path in Transportation Systems. Accessed September 4, 2021, from https://www.researchgate.net/publication/325415675_Usage_of_the_A_Algorithm_to_Find_the_Shortest_Path_in_Transportation_Systems.

Jacobson, L. (2013). *Simulated annealing for beginners.* Accessed August 24, 2021, from https://www.theprojectspot.com/tutorial-post/simulated-annealing-algorithm-for-beginners/6.  

Lester, P. (2005). *A\* pathfinding for beginners.* Accessed September 4, 2021, from http://csis.pace.edu/~benjamin/teaching/cs627/webfiles/Astar.pdf.  

Lojkine, O. (2018). *Salesman.* Accessed August 24, 2021, from https://github.com/lovasoa/salesman.js.  

Press, W. H., Teukolsky, S.A, Vetterling, W.T., & Flannery, B.P. (1992). *Numerical recipes in C (2nd ed.).* Cambridge, UK: Cambridge University Press.  

Roy, B. (2019). *A-Star (A\*) search algorithm.* Accessed September 4, 2021, from https://towardsdatascience.com/a-star-a-search-algorithm-eb495fb156bb.  

Schneider, T. (2014). *The traveling salesman with simulated annealing, R, and Shiny.* Accessed August 24, 2021, from https://toddwschneider.com/posts/traveling-salesman-with-simulated-annealing-r-and-shiny/.  

Swift, N. (2017). *Easy A\* (star) pathfinding.* Accessed September 4, 2021, from https://medium.com/@nicholas.w.swift/easy-a-star-pathfinding-7e6689c7f7b2.  

Walker, J. (2018). *Simulated annealing – The travelling salesman problem.* Accessed August 24, 2021, from https://www.fourmilab.ch/documents/travelling/anneal/.               