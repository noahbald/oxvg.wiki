OXVG's artifacts are distributed in the following ways

- [Binaries](https://github.com/noahbald/oxvg/releases) for use as an executable
- [Crates](https://github.com/noahbald/oxvg/tree/main/crates) for use as a Rust dependency
- [Packages](https://github.com/noahbald/oxvg/tree/main/packages) for use as a Node dependency

# Overview

OXVG processed documents through a series of tasks. Whether this is optimising, linting, or transforming it always runs as a set of tasks against a parsed document.

## Phases

```mermaid
stateDiagram-v2
  [*] --> Parse

  state fork_state <<fork>>
    Parse --> fork_state
    fork_state --> markup5ever
    fork_state --> roxmltree

    state join_state <<join>>
    markup5ever --> join_state
    roxmltree --> join_state

    note left of join_state
      parsers build to common tree representation
    end note
stateDiagram-v2
  [*] --> Parse

  state fork_state <<fork>> {
    Parse --> fork_state
    fork_state --> markup5ever
    fork_state --> roxmltree

    state join_state <<join>>
    markup5ever --> join_state
    roxmltree --> join_state
    join_state --> Process
  
  Process --> [*]

    join_state --> Process

  note right of Process
    processors visit and may may manipulate the tree
  end note

  Process --> Output
  Output --> [*]
```

OXVG will process documents in three phases

1. Parse an SVG document using one of the parsers in `oxvg_ast::parse` into a tree represented as `oxvg_ast::node::Ref`
2. The tasks to process the document (e.g. those in `oxvg_optimiser::jobs`) will each run against the document by implementing `oxvg_ast::visitor::Visitor` to walk across the document and manipulate it as needed.
3. Once the tasks are completed, oxvg will output the result as needed. This is usually by serializing the tree using `oxvg_ast::serialize::Node`

## Tree Representation

There are two main parts to the representation of an SVG

- AST, in `oxvg_ast` which represents the tree of nodes in an SVG document
- Collections, in `oxvg_ast`, which represents the different types of elements, attributes, and data in an SVG document

## Processors

There are three planned processors

- Optimiser, in `oxvg_optimiser`, to shrink an SVG document
- Linter, in `oxvg_lint`, to report errors to stdout or lang-server
- Actions, in `oxvg_actions`, to process commands sent by an editor to manipulate the document