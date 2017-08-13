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

1. From the original decorated tree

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

### Calculating positions
fgfg