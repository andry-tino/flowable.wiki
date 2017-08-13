This page explains the algorithm being used to generate the layout.

## Introduction
The parser takes as input the list of flows between blocks. The hypothesis (at parsing time) are:

- The dimension (width and height) of each block's rectangle in the page (in pixels) are known.
- Flows can be specified in any order.

The rendering assumptions are:

- When rendered, a block is displayed on page as an absolutely positioned `<div>` element.

## Layout generation
Generating the layout consists of finding, for each block, the values of its absolute coordinates on page: (CSS) `top` and `left`.

### Algorithm
In order to calculate the position of each block, the following operations are performed in order:

1. The _flow tree_ is built.
2. The _flow tree_ is decorated.
3. The position calculation is performed by traversing the tree using a depth-first + left-to-right traversal strategy.

---

### Building the tree
sdsd

### Decorating the tree
asas

### Calculating positions
fgfg