The optimiser feature of OXVG aims to be a native drop-in replacement to SVGO. It will take an SVG document and transform it to produce an SVG with a smaller file-size and more compressable content.

# SVGO Parity

There are some differences to SVGO driven both by the limitation and advantages of writing such a library natively. Some notable differences are as follows.

## Configuration
By using Serde to parse configuration files it has to fit a concrete structure. In order to have a configuration exactly the same as SVGO we would have to implement too many custom de-serializations.

- **Configuration Structure**: To improve the simplicity of OXVG as a Rust program, the configuration structure is somewhat different. A utility is available in the napi and wasm packages to handle SVGO configs.

## DOM parsing & serialization

SVGO uses a fork of [sax](https://github.com/svg/sax) and [css-tree](https://github.com/csstree/csstree) to parse SVG documents which are well-regarded libraries in the JavaScript ecosystem.
These parsers break the document into an AST represented as an object tree of string values.

With OXVG we use our own SVG representation and LightningCss, which provides a rich representation of document values. This rich type system is partly what allow us to run faster and more extensive optimisations. Each type only needs to be parsed once and then they can apply their own granular optimisations upon themselves.

This means, at a general level, you may notice the following differences to SVGO

- Attribute and CSS values may be minified despite turning off certain jobs/plugins.
- CData sections will always be converted to text.
- Optimisations are [_more_ correct](https://github.com/noahbald/oxvg/wiki/Correctness), producing fewer broken documents.
- XML namespaces are handled more effectively

## Jobs/Plugins
Each plugin has it's differences documented in the [optimiser docs](https://docs.rs/oxvg_optimiser/latest/oxvg_optimiser/)