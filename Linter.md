The linter analyses an SVG document to find and report problems with the document's contents.

# Planned rules

- no-unknown-elements: reports elements that don't belong to it's parent's content-model
- no-unknown-attributes: reports attributes that don't belong to it's element's content model
- no-deprecated: reports elements and attributes that will be removed in SVG 2
- no-default-attributes: reports attributes that match their default value
- no-editor-data: reports namespaces that belong to an editor
- no-xlink: reports attributes in the xlink namespace
- unused-id: reports ids unreferences by styles, urls, etc.
- unused-xmlns: reports xmlns declarations that are unused
- invalid-attributes: reports attribute with invalid values
- missing-xmlns: reports documents that are missing an svg xmlns
- missing-expected-attributes: reports elements missing an important attribute

# Usage

The linter can be used either as a binary or as a language server.

As a binary you can walk through a directory and the linter will report any problems it finds.

As a language server you can view problems directly in your editor.