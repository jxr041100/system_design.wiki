Welcome to the system_design wiki!

Tradition algorithm:

KMP algorithm, pattern matching problem; 
7 int *compute_prefix_function(char *pattern, int psize) 
8 { 
9 	int k = -1; 
10 	int i = 1; 
11 	int *pi = malloc(sizeof(int)*psize); 
12 	if (!pi) 
13 		return NULL; 
14 
 
15 	pi[0] = k; 
16 	for (i = 1; i < psize; i++) { 
17 		while (k > -1 && pattern[k+1] != pattern[i]) 
18 			k = pi[k]; 
19 		if (pattern[i] == pattern[k+1]) 
20 			k++; 
21 		pi[i] = k; 
22 	} 
23 	return pi; 
24 } 
25 
 
26 int kmp(char *target, int tsize, char *pattern, int psize) 
27 { 
28 	int i; 
29 	int *pi = compute_prefix_function(pattern, psize); 
30 	int k = -1; 
31 	if (!pi) 
32 		return -1; 
33 	for (i = 0; i < tsize; i++) { 
34 		while (k > -1 && pattern[k+1] != target[i]) 
35 			k = pi[k]; 
36 		if (target[i] == pattern[k+1]) 
37 			k++; 
38 		if (k == psize - 1) { 
39 			free(pi); 
40 			return i-k; 
41 		} 
42 	} 
43 	free(pi); 
44 	return -1; 
45 } 


Union Find algorithm

6 class WeightedUnion2DFind 
7 { 
8 public: 
9     WeightedUnion2DFind(int m, int n,int cnt) 
10     { 
11         for(int i = 0;i<m*n;i++) ids.push_back(i); 
12         for(int i = 0;i<m*n;i++) szs.push_back(1); 
13         count = cnt; 
14         M = m; 
15         N = n; 
16     } 
17     int size(){return count++;} 
18      
19     // find root id for current node 
20     int find(int p) 
21     { 
22          while(p!=ids[p]) p= ids[p]; 
23          return p; 
24     } 
25 
 
26     bool connected(int p,int q) 
27     { 
28         return find(p) == find(q); 
29     } 
30     void Union(int p, int q) //replace the sets containing two items by their union. 
31     { 
32         int rootP = find(p); 
33         int rootQ = find(q); 
34         if (rootP == rootQ) 
35             return; 
36          
37         if (szs[rootP] < szs[rootQ]) ids[rootP] = rootQ; 
38         else if (szs[rootP] == szs[rootQ]) { 
39             ids[rootQ] = rootP; 
40             szs[rootP] += 1; 
41         }  
42         else  
43             ids[rootQ] = rootP; 
44         count--; 
45     } 
46 private: 
47       vector<int> ids; // id[i] = parent of i 
48       vector<int> szs; // sz[i] = number of objects in subtree rooted at i 
49       int M,N,count; 
50 }; 

