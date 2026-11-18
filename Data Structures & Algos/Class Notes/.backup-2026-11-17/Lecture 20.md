# Hash Tables
### Hashing in Mapping keys to table entries using a hash function 

Key -> Hash Function -> Hash Address 

- Hash Function takes key argument 
- key is unique value 
### Collision(s)
A collision is when a key is assigned to an address that already has data stored 
- To fix a collision a collision resolution is required 

### Hashing issues 
1. Table Size 
	- Static table (static hashing)
	- Dynamic table (dynamic hashing)
2. Collision resolution for static hashing (Open addressing techniques)
	1. Linear probing - check every space in the hashtable for an empty space (d + 1, d+2,...,d-1)
	2. Quadratic probing - check every squared spaced so values are next to each other d + 1^2 ,d+2^2 , d+3^2 
	3. Double hashing - using second hash function to generate the increment for each key: H(k) + H'(k)* j 
Note: when probing you probe half the size of the table which will tell you if it's unhashable 
### Speeds of algos related to hashing
1. Linear search - O(n)
2. Binary search - O(log2n)
3. Hashing - O(1) 

Example question(on final): 
The hashing function: H(k) = k mod 20 
Collision resolution: Quadratic probing
keys: 7, 15, 27, 35, 65, 47, 67