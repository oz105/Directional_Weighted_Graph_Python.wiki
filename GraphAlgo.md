## Graph_Algo
This class implements the interface GraphAlgoInterface, it creates a new type, that contains only a graph named graph_algo.
This class contains methods that help the user to get information about the graph and about nodes and edges in it.

#### the methods we have in this Class are :
1. init - this method initialize the graph, which this set algorithms operates on.
2. getGraph - this method will return the DWGraph of which this class works on.
3. shortestPath - we need to give 2 keys of nodes and this method will reurns a List of nodes of the shortest path between them
                  and the weight of the path if no such path it will returns (inf , []). Use in Dijkstra algorithm we will explain about this 
                  algorithm below.
4. save - saves this DIGraph to the given file name save it in Json file.
5. load - This method load a graph to this graph algorithm.need to give this method Json file.
6. connected_component - there is 2 method with that name one of them return a list of lists that contains all the scc (strongly connected 
                         component) in the graph and the other will return only the scc of particular node we will give the method the id. 
7.plot graph - this method will open a window that draw the graph this object holds 
               

its look like this:


![](https://github.com/oz105/Directional_Weighted_Graph_Python/blob/main/wiki%20Images/1.jpg)







 ![](https://github.com/oz105/Directional_Weighted_Graph_Python/blob/main/wiki%20Images/2.jpg)




### the algorithms we use:


#### Kosaraju's algorithm - for scc

First of all, this is a method that didn't come from the interface, but if helps the method that the interface does contain. This method named kosarajus, it gets a int named start from the graph, and the method run on the graph from this node start 2 times. In the first time we will run over it by the direction of the edges and to every node we mange to get we save his id in  dictionary called "visited" and changed his value to "1" keep runnig until we succeeded run the all nodes we can reach to. Now we will run again the secound time , but in this run we will run on the oppsite direction of the edges because we want to check if there is a way to get to the node start from each node we get in the first run time. Again we have a dictionary called "oppsite_visited"  and evrey node we reach to we will change his value in the dictionary to "1" when we done we will take only the nodes that shows up in both dictionarys meaning in the list we will return only nodes that present in the dictionary called "oppsite_visited" and present in the dictionary called "visited". this method will help us to implements the method connected_component.

#### Dijkstra algorithm - for shorthest path

this method implements the Dijkstra algorithm.
in this method we will mark all the nodes as unvisited (Tag = 0 -> means unvisited)
and we will mark the weight of every node as infinity (Weight = Infinity)
we will create a PriorityQueue that will be give Priority base on the smallest weight
During the algorithm for every node we will saved 3 things
his weight form the src node - this will be store in the weight
and from who he gets that weight - this will be store in the get_from (the key of the node)
and if we visit in some node - this will be store in the tag.
and when we first visit in some node (means his tag = 0 )
we add him to the PriorityQueue .
the algorithm ends when the PriorityQueue is empty .
In the end of the algorithm each node will hold 3 things
1.the smallest weight from src node - will be store in the weight.
2.from who he gets this weight - will be store in the get_from.
3.if the node have been visited or not - will hold in the tag. 