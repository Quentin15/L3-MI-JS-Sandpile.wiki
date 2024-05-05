A tile with `n` edges, when created, can have at most `n` neighbors (`limit = n`).

Two tiles are neighbors if one of these conditions is satisfied:

1) Two tiles share at least `one identical edge` (two edges [AB] and [CD] are identical if A = C and B = D).

![Share one same edge](https://github.com/Quentin15/L3-MI-JS-Sandpile/assets/60326827/3c05cc2d-4d57-4c21-9ee5-e3419e75e45f)
![Share more than one same edge](https://github.com/Quentin15/L3-MI-JS-Sandpile/assets/60326827/48c4585f-e7c3-41de-b988-acce7a5eb528)

2) Two tiles share at least `a part of one edge` (two edges [AB] and [CD] share a part if C ∈ [AB], B ∈ [CD] and B ≠ C).

![Share one edge part](https://github.com/Quentin15/L3-MI-JS-Sandpile/assets/60326827/69460c0c-b11c-4016-8d2a-4aa1e0eaf4fe)
![Multiple neighbors on one edge](https://github.com/Quentin15/L3-MI-JS-Sandpile/assets/60326827/dedbe51b-a429-421e-ab5d-ddf80946d99c)

<ins>Remark:</ins> in 2, if A = C and B = D, we get 1.


***


We give three different functions for neighborhood:
> * n = number of tile's edges,
> * nbA = number of adjacent tiles,
> * nbE = number of edges in the void (no adjacent tile from this edge),
> * nbS = number of shared edge parts.

- **Sending through each edge**: `limit = n`, two tiles are neighbors if they share at least one same edge, one grain will be sent through each edge.
- **Sending to adjacent neighbors**: `limit = nA + nE`, two tiles are neighbors if they share at least a part of one edge, one grain will be sent to each adjacent tile and through each edge in the void.
- **Sending through each shared edge part**: `limit = nS + nE`, two tiles are neighbors if they share at least a part of one edge, one grain will be sent through each shared edge part (one to each edge in the void and `nS` to each adjacent tile that shares `nS` edge parts).

