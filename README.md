This project combines graph analytics and recommender systems.  
It is divided into three main parts:

- Part 1: Community Detection (Structural Analysis)
- Part 2: Information Diffusion (Dynamic Analysis)
- Part 3: User-Based Collaborative Filtering (Recommender System)

---

# Part 1: Community Detection using Spectral Clustering

## Dataset Used
Zachary’s Karate Club Network (from NetworkX)

- 34 nodes representing members of a karate club
- Edges represent social relationships
- A real-world social network that eventually split into two factions

---

## Objective
To analyze the structural properties of the social network and automatically detect hidden communities using spectral clustering.

---

## Steps Performed

1. We load the Zachary’s Karate Club graph using NetworkX.

2. We convert the graph into an adjacency matrix representation.

3. We compute the degree matrix and construct the normalized graph Laplacian:

   L = I − D^(-1/2) A D^(-1/2)

4. We perform eigen decomposition on the Laplacian matrix to obtain eigenvalues and eigenvectors.

5. We apply the eigengap heuristic to determine the optimal number of clusters.

6. We apply Spectral Clustering using the selected eigenvectors to assign community labels.

7. We evaluate clustering quality using modularity.

---

## What We Demonstrate

- The network has meaningful internal structure.
- Spectral clustering can uncover natural communities.
- Social networks are organized into groups rather than random connections.

---

# Part 2: Information Diffusion using Independent Cascade Model

## Dataset Used
Zachary’s Karate Club Network (same dataset as Part 1)

The same network is analyzed from a dynamic perspective.

---

## Objective
To simulate how influence or information spreads across a social network and study diffusion behavior.

---

## Steps Performed

1. We select seed nodes (typically high-degree nodes) as starting points.

2. We implement the Independent Cascade diffusion model:
   - Active nodes attempt to activate their neighbors.
   - Each edge has a fixed activation probability.
   - Each edge gets only one activation attempt.

3. We simulate the process iteratively until no new activations occur.

4. We track activation history at each time step.

5. We compute diffusion metrics:
   - Final spread size
   - Percentage of network influenced
   - Number of steps to convergence

---

## What We Demonstrate

- Influence spread depends on network topology.
- Highly connected nodes are critical for propagation.
- Community structure can affect diffusion patterns.

---

# Part 3: User-Based Collaborative Filtering Recommender System

## Dataset Used
Synthetic MovieLens-style dataset generated programmatically.

The dataset contains:
- user_id
- movie_title
- rating (1–5 scale)

The ratings are generated using:
- Base rating
- User bias
- Item bias
- Random noise

---

## Objective
To build a user-based collaborative filtering recommender system that predicts missing ratings and evaluates recommendation quality.

---

## Steps Performed

1. We generate a synthetic user–movie rating dataset.

2. We perform Exploratory Data Analysis (EDA):
   - Ratings per user
   - Ratings per item
   - Distribution of rating values

3. We split the dataset into:
   - 80% training data
   - 20% testing data

4. We build a user–item matrix using only training data.

5. We apply mean centering to remove user bias.

6. We compute cosine similarity between users.

7. We predict missing ratings in the test set using weighted averages of similar users.

8. We compare predicted ratings with actual ratings using:
   - RMSE
   - MAE
   - Ranking metrics such as Precision@K

---

## What We Demonstrate

- Similar users tend to have similar preferences.
- Ratings can be predicted using neighborhood-based similarity.
- Model performance can be evaluated using regression and ranking metrics.
- Collaborative filtering can generalize to unseen data.

---

# Overall Conceptual Insight

Part 1 analyzes the structural properties of a social network.

Part 2 analyzes dynamic influence propagation on that structure.

Part 3 builds a predictive personalization system using collaborative filtering.
