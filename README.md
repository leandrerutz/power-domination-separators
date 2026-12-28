# Power domination and balanced vertex separators in cubic planar graphs

Leandre Rutz · Manuscript dated 3 December 2026 · Posted to GitHub 3 December 2026

[Read the paper (PDF)](Rutz-Power-Domination-Separators.pdf) · [LaTeX source](Rutz-Power-Domination-Separators.tex)

An AutoGraphForge conjecture proposed that, in a cubic planar graph, the minimum number of vertices needed to split the graph into balanced pieces is at most two more than the number of sensors needed to observe it by power domination. The dodecahedral graph already breaks the bound. Two sensors suffice, but a balanced split requires deleting six vertices.

## How the proof works

The paper constructs a family of graphs to measure how large the gap can get. Start with an even number of parallel paths, called rails. Join them in a cycle at each end and connect alternating pairs of rails in each interior layer. Every vertex then has three neighbors, and the layers can be drawn as concentric polygons without crossing edges.

In the six-rail example, two sensors cover the outer rim. Once a layer is observed, each vertex can expose its one remaining unobserved neighbor in the next layer. This reaches all 150 vertices. Deleting the six vertices of the middle layer leaves two pieces of 72 vertices each. Deleting five or fewer leaves an intact rail connecting enough untouched layers to keep at least 84 vertices together.

For an even rail count $m$ of at least four, the same argument gives a minimum separator of size $m$ and a minimum sensor count of $\lceil m/3\rceil$. The gap grows without bound, and the ratio reaches three whenever $m$ is divisible by six. The end of the LaTeX source includes the separate Python/NetworkX check for the dodecahedral graph. [Original conjecture](https://github.com/JanPastorek/AutoGraphForge/blob/4d1a8afc99447cacd2328cca20e47b6493e8dbc5/results/survivors_by_touch.txt#L1535)

## Authorship and AI assistance

Leandre Rutz directed the research throughout. He used OpenAI Codex to help develop the proof for the family of cubic planar graphs, test the construction for several rail counts and check the dodecahedral example. Codex also helped draft and revise the paper.

The author takes full responsibility for the accuracy and content of the paper.
