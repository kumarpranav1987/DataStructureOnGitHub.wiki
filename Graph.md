### Data Structures For Graphs
* Adjacency Matrix
* Adjacency List
### Graph Traversal
* BFS 

* DFS
## Types
### Undirected Graph  
**DFS Edge Types**  
1)Tree Edge  
2)Back Edge  
_**Read and Solve below Topics from Hackerearth**_  
**a) Articulation Point Or Cut Vertex**  
**b) Biconnected Graph**  
**c) BiConnected Components**  
1. [Hacker Earth Tutorial](https://www.hackerearth.com/practice/algorithms/graphs/biconnected-components/tutorial/) 
 
**d) Bridge In Graph**
### Directed 
**DFS Edge Types**  
1)Tree Edge  
2)Back Edge  
3)Forward Edge  
4)Cross Edge  
```
int edge_classification(int x, int y){  
   if (parent[y] == x) return(TREE);  
   if (discovered[y] && !processed[y]) return(BACK);  
   if (processed[y] && (entry_time[y]>entry_time[x])) return(FORWARD);  
   if (processed[y] && (entry_time[y]<entry_time[x])) return(CROSS);  
}
```



**Topological Sorting And All Possible Topological Sort of a given Graph**  
1. [Look at Second Approach in HackerEarth](https://www.hackerearth.com/practice/algorithms/graphs/topological-sort/tutorial/)  
2. [Other Way to Find Topological Sort](https://www.techiedelight.com/topological-sorting-dag/)  
3. [Kahn's Topological Sort Algorithm](https://www.techiedelight.com/kahn-topological-sort-algorithm/)  

**Strongly Connected Components**  
1. [HackerEarth Strongly Connected Components Tutorial](https://www.hackerearth.com/practice/algorithms/graphs/strongly-connected-components/tutorial/)
2. [Geeks For Geeks Strongly Connected Components Tutorial](https://www.geeksforgeeks.org/strongly-connected-components/)
