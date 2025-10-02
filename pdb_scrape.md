```mermaid

flowchart TD
A[PDB metadata query] --> B[Filter by method, quality
and length 50–200]
B --> C[Fetch mmCIF / PDB files]
C --> D[Extract chains & clean
pdb_selchain + remove HETATM]
D --> E[Map domains
CATH / SCOPe]
E --> F[Select single-domain entries]
F --> G[Deduplicate sequences
CD-HIT / PISCES]
G --> H[Run DSSP → Q8 labels]
H --> I[Build SSE segments
bounds and types]
I --> J[Compute SSE geometry
centroids / axes / direction]
J --> K[Compute pairwise targets
contacts / distances / angles]
K --> L[Save sse_graph.npz per sample
+ manifest.csv]
L --> M[Stratified split by CATH topology
train / val / test]
M --> N[Sanity checks and visualization]
N --> O[Dataset ready for training]
