This article explains the syntax used to create layouts.

## Markdown based
The content can be formatted using [Markdown](https://en.wikipedia.org/wiki/Markdown). Each single piece of content is called a _content block_. Connections between blocs are called _flows_.

## Defining blocks
To define a block, one simply starts a new MD `<h1>`:

```markdown
# This is a block
This is the content of the block. The ID of the block is: "this-is-a-block".
```

**Fast IDs**
It is possible to define IDs for each block by using the following notation in the title of the block:

```markdown
# a:This is a block
This is the content of the block. The ID of the block is either: "this-is-a-block" or "a".
```

IDs are important in order to define flows between blocks.

## Creating flows
sfgd