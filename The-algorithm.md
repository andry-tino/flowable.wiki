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
From the flow list, a tree is generated. An important assumption is considered: **A unique root must be present**. If the root is not found and more trees are detected, the algorithm will fail (or just consider the first tree).

For instance, the following flows:

```
a -> b
a => c
b => d
```

Will generate this tree:

```
a
├── b
│   ├── d
├── c
```

The order in which children will appear is the same as the one in the list.

### Decorating the tree
It is necessary to decorate each arc with an information indicating the type of flow:

- `d = down`
- `u = up`
- `l = left`
- `r = right`

In the previous example, the tree becomes:

```
a
├─<d>─ b
│   ├─<l>─ d
├─<l>─ c
```

#### Directional trees
Actually, the procedure of decorating the tree, generates up to 4 different directional trees. The procedure for generating the d-trees is the following:

1. The original decorated tree is taken as input.
2. One direction among `d`, `u`, `l` and `r` is provided as input too.
3. The tree is traversed entirely (no specific approach required).
4. For each node, all children are considered.
5. One child is emitted in the output tree only if the relationship with the current node (parent) is decorated with the desired direction, otherwise the node is not added.
6. Non-added nodes are still considered for traversal, but one level will be skipped.

In our example, one tree for `d` connections:

```
a
├── b
```

And one for `l` connections are generated:

```
a
├── d
├── c
```

In the last example, it is possible to see how the level for node `b` is skipped and `d` is added as a child of `a`: `b`'s parent.

### Calculating positions
In order to calculate all positions, all d-trees must be considered.

- D-trees for `l` and `r` will evaluate `width` values.
- D-trees for `u` and `d` will evaluate `height` values.

Each directional tree is traversed from left to right and depth-first. The procedure will be illustrated for `l` and `r` d-trees, but it can be extended to the other type by replacing `width` values to `height` values.

1. Starting from the root of the d-tree.
2. The current node `c` is decorated with `x_i = c.width`.
3. Every child, as the traversal proceeds, `c_k` will calculate: `x_(i+1) = x_i + c_k.width`.