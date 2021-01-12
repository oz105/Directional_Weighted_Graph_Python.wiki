As we say in the Home page the class DiGraph implements the interface GraphInterface, and create a new type of object. The graph is directed, which means that connection between two nodes isn't symmetric.
In DiGraph we used in dictionary named vertices_of_graph this dictionary holds all the node data of the graph i.e. holds the vertices of the graph.

### the methods we have in this Class are :
1. addNode - we need to give this method a key we want to add to the graph if there is such key will do nothing , add it otherwise.

2. add edge - we need to give 2 keys and weight and than it will make an edge between this keys and the weight of this edge will be the weight we put in.
  if one of the keys not in the graph will do nothing.
  
3. removeNode - we need to give this method a key and it will delete the node from the graph including all his edges ,come out from him and come to him.
4. removeEdge - we need to give this method 2 keys and it will remove the specific edge between them if there is no edge like this it will do noting.

5.get_all_v - we give nothing to this method and it will return to us a dictionary named vertices_of_graph that holds all the vertices of the graph the key is the id     of the node and the value is the node itself.

6.all_in_edges_of_node - we need to give this method a key and it will return dictionary of all the edges come to him in the key we will have the src node in the value   we will hold the weight of the edge.

7.all_out_edges_of_node - we need to give this method a key and it will return dictionary of all the edges come from him. in the key we will have the dest node in the   value we will hold the weight of the edge.

8. v_size - this method will return the number of the vertices in the graph .
9. e_size - this method will return the number of the edges in the graph .
10. get_mc - this method will return the number of the changes in the graph .
11. __eq__ -> equals - we need to give this method a DiGraph and it will return true if this graph and the graph we gave is the same . 


