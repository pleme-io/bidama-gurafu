# bidama-gurafu

gurafu (グラフ): graph — directed graphs as values: build from edge pairs, add and remove nodes and edges, neighbors, reverse, subgraph, reachable, leaves, a topological order in sorted layers that refuses a cycle by naming it, the cycle itself, and a node's depth

gurafu (グラフ): a blue bidama: graph — directed graphs as values

## Use

In a project's Bluefile:

```
source("bidama-gurafu", "github:pleme-io/bidama-gurafu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("gurafu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/gurafu/gurafu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/gurafu` with its history.
