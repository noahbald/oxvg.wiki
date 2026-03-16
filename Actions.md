> [!WARNING]
> Actions is in the planning stage

# Overview

Actions are intended to be a set of commands that can be used by a scripting language or GUI to provide an editor-like experience. Actions have the following features, except where explicitly stated otherwise.

- **Replayable**: Each action is a pure function over the document. If you "rewind" the history and then replay those actions, then the output will be identical. 
- **Embedded State**: Each action produces a document with an `oxvg:state` element that will be referenced by proceeding actions.
- **Pure SVG**: Actions reflect what is achievable purely through SVG and doesn't include advanced graphics manipulation beyond that.
- **Headless**: Actions do as much as possible without depending on the box-model/rendering.


## Integration

Actions will be completely self-contained within OXVG. An application can pass an SVG to OXVG with a list of actions. OXVG will then respond with an SVG containing an `oxvg:state` element for selections, history, state, etc.

## Actions

An action is essentially a method which takes in some arguments and changes the state of the application. Actions are pure functions; the application is expected to take the result and update it's own state to send to the next action.

All actions act upon a document and accept primitive arguments. For example, as a library the interface may look like this.

```js
const actor = new Actor(svgString);
actor.select("#main").delete();
```

Or as a terminal program

```sh
cat example.svg | oxvg action -- -select #main -delete
```

Action interfaces here will be outlined as follows

```
.<action-name>(<list-of args>) -> <list of updated `oxvg:state`>
```

### Responses

After all specified actions are completed, a response will be generated containing an `oxvg:state` element at the end of the document. The state should be treated as a read-only specification of information that the client can use to display information to the user.

The state has a shape similar to the following.

```rust
struct State {
  /// List of actions that mutated the original document/state to
  /// reach the current document
  history: Vec<Action>,
  /// List of actions to be handled by the client 
  ui: Vec<UIAction>,
  /// Info applicable to the selected element(s)
  info: Info,
  /// List of selections by allocation ID
  selection: Vec<usize>,
  /// Elements selected at last `copy` command
  clipboard: Vec<Node>,
  /// Elements with SVG violations
  issues: Vec<Issue>,
}

enum UIAction {
  /// Display dialog with markdown content
  Dialog { content: String },
  /// Write content to clipboard
  Clipboard { content: String },
  /// Form to be completed by the user to apply to the next action.
  Form { fields: Vec<Field>, target: Action },
}

struct Info {
  content_model: Vec<ContentModel>,
  attributes: Vec<AttrModel>,
  text: Option<String>,
}

enum ContentModel {
  Category {
    id: ElementCategory,
    elements: Vec<Element>,
  },
  Element(Element),
}

enum AttrModel {
  Group {
    id: AttributeGroup,
    attrs: Vec<Attr>,
  },
  Attr(Attr),
}

struct Element {
  id: ElementId,
}

struct Attr {
  id: AttrId,
  type: ContentType,
}

struct Issue {
	type: IssueType,
	id: ElementId,
	name: String,
}

enum IssueType {
	UnknownElement,
	UnknownAttribute,
	name: String,
}
```

```xml
<oxvg:state>
  <!-- List of actions applied to the source document -->
  <oxvg:history>
    <oxvg:action oxvg:id="Select">
      <oxvg:arg>#main</oxvg:arg>
    </oxvg:action>
  </oxvg:history>
  <!-- List of actions to be handled by the client -->
  <oxvg:ui>
    <oxvg:dialog>Hello, world!</oxvg:dialog>
    <oxvg:clipboard>Lorem ipsum</oxvg:clipboard>
  </oxvg:ui>
  <!-- List of selections by allocation-id -->
  <!-- Info applicable to the selected element(s) -->
  <oxvg:selection oxvg:ids="1">
    <oxvg:element-id oxvg:id="a" />
    <!-- List of shared data points that can be set -->
    <oxvg:content-model>
      <oxvg:category oxvg:id="Animation">
        <oxvg:element-id oxvg:id="Animate" />
        <!-- ... -->
      </oxvg:category>
      <oxvg:element-id oxvg:id="a" />
    </oxvg:content-model>
    <!-- List of attributes that can be set -->
    <oxvg:attributes>
      <oxvg:group oxvg:id="aria">
        <oxvg:attr oxvg:id="AriaActiveDescendant" oxvg:type="IDReference" />
        <!-- ... -->
      </oxvg:group>
      <oxvg:attr oxvg:id="XText" oxvg:type="input" oxvg:value="0" />
      <oxvg:attr oxvg:id="YText" oxvg:type="input" oxvg:value="hi" oxvg:invalid="" />
    </oxvg:attributes>
  </oxvg:selection>
  <!-- Elements selected at last `copy` command -->
  <oxvg:clipboard>
    <text>Hello, world!</text>
  </oxvg:clipboard>
  <!-- Elements with SVG violations -->
  <oxvg:issues>
    <oxvg:issue oxvg:type="unknown-element" oxvg:id="1" oxvg:name="foo" />
    <oxvg:issue oxvg:type="unknown-attr" oxvg:id="1" oxvg:name="bar" />
  </oxvg:issues>
</oxvg:state>
```

HTML elements may also be given attributes, which can be used for styling or displaying inline information.

```xml
<html-element oxvg:selected />
```

### The Global Action

After OXVG actions parses an SVG, it will initialise the document with annotations using `oxvg` namespaced elements and attributes.

```svg
<!-- input -->
<svg>
  <path d="M0 0" />
</svg>

<!-- output -->
<svg xmlns:oxvg="oxvg.noahwbaldwin.me">
  <path d="M 0 0" />
  <oxvg:state />
</svg>
```

If there is already a state, the initialisation action will always do the following

- Clear any already set `oxvg:ui` data
- Clear any already set `oxvg:info` data to match the latest selection. `oxvg:info` will then be set again once all actions are completed.

Once all actions are completed, it will then do the following
- Update `oxvg:selections` to match new allocation IDs
- Update `oxvg:selected` for each SVG element

> [!NOTE]
> The allocation ID will always be the index of the node within the document in a DFS traversal. As long as modifications to the document are handled via OXVG, the state will match these IDs.
> External modifications to the document may invalidate existing allocation IDs.

```
.<init>() -> document, state
```

### UI

UI actions take the state and produce some UI output to the user application. 

#### About

Returns version and application info

```
.about() -> ui: dialog
```

#### Action List

Returns the list of actions and their specification.

```
.actionList() -> ui: dialog
```

#### Copy

Copy the selected element(s) to clipboard, separated by newline. Adds deep copy of selected elements to `<oxvg:clipboard>`.

```
.copy() -> history, clipboard, ui: clipboard
```

### Manipulation

Manipulation actions directly change the contents of the SVG document.

#### Attr

Sets the attribute of selected elements to the given value. Has no effect if the element doesn't accept the attribute as part of their [[content-model](https://svgwg.org/svg2-draft/eltindex.html)](https://svgwg.org/svg2-draft/eltindex.html).

```
.attr(<ATTR-ID>, <STRING>) -> history, document
```

#### Class

Toggles the class of the selected elements with the given class name by removing the class when present, or adding the class when not.

```
.class(<NAME>) -> history, document
```
#### Clone

> [!WARNING]
> May cause SVG content-model violation.

Creates a `<use>` element for each selected element, referencing it by `id`. Adds a random `id` if not present. Selects the new `use` elements.

```
.clone() -> history, document, selection
```

#### Delete

Removes each selected element from the document. Deselects.

```
.delete() -> history, document, selection
```

#### Duplicate

Creates a deep copy of each selected element and puts it after the selected element. Selection moved to copies.

```
.duplicate() -> history, document, selection
```

#### Flatten

> [!WARNING]
> May cause SVG content-model violation.

Removes the selected elements, replacing itself with it's children. Selection moved to children.

```
.flatten() -> history, document, selection
```

#### Insert

Creates a new element and inserts it into the current selection. Selects the new elements. Has no effect if the parent doesn't accept the tag as a child of it's [[content-model](https://svgwg.org/svg2-draft/eltindex.html)](https://svgwg.org/svg2-draft/eltindex.html).

```
.insert(<ELEMENT-TAG>) -> history, document, selection
```

#### Optimise

> [!CAUTION]
> This will destroy the OXVG's state, and should only be used when done with actions to produce a clean SVG.

Runs a set of optimisation jobs upon the document, accepts a JSON string matching the "optimisation" option in [`[oxvgrc.json](https://github.com/noahbald/oxvg/wiki/Configuration)`](https://github.com/noahbald/oxvg/wiki/Configuration). Also has the effect of the "Forget" action.

```
.optimise(<CONFIG>) -> document, state
```
#### Paste

> [!WARNING]
> Paste is not checked for validity and may procure duplicate ids or other SVG violations. Invalid XML will return an error.

> [!WARNING]
> May cause SVG content-model violation.

Parse the given text as XML/SVG and paste it after the last selected element. If omitted, uses the content in `<oxvg:clipboard>`. If both are empty, does nothing. Selects the root of the pasted tree.

```
.paste(<TEXT?>) -> document, history, selection
```

#### Path

For selected elements with path data, merges the paths by some operation. Each merge will be applied to the selections sequentially. Merges will be effective on the front-most element.

A selected element will be filtered if the element is not a `path` element, has no `d` attribute, or has children.
The merge will keep only the front-most element's attributes, omitting any attributes applied to other elements.

##### Intersect

Merges the paths, producing a path that fills the area that the paths overlapped. Deselects any removed paths.

```
.pathIntersect() -> document, history, selection
```

##### Union

Merges the paths, producing a path that fills the area that both the paths covered. Deselects any removed paths.

```
.pathUnion() -> document, history, selection
```

##### Subtract

Merges the paths, producing a path that fills the area that the paths hadn't overlapped. Deselects any removed paths.

```
.pathSubtract() -> document, history, selection
```

#### Style

Appends the style to the selected elements' style list. Has no effect of elements that don't accept `style` as part of their [[content-model](https://svgwg.org/svg2-draft/attindex.html)](https://svgwg.org/svg2-draft/attindex.html).

```
.style(<PROPERTY>, <VALUE>) -> document, history
```

#### Transform

Each transform action appends to the selected elements' `transform` attribute. Has no effect on elements that don't accept `transform` as part of their [[content-model](https://www.w3.org/TR/2011/REC-SVG11-20110816/attindex.html)](https://www.w3.org/TR/2011/REC-SVG11-20110816/attindex.html). Applies transforms in SVG 1.1 format, including units.

```
.matrix(<A>, <B>, <C>, <D>, <E>, <F>) -> document, history
```

```
.translate(<X>, <Y?>) -> document, history
```

```
.scale(<X>, <Y?>) -> document, history
```

```
.rotate(<DEG>, (<X>, <Y>?)) -> document, history
```

```
.skewX(<ANGLE>) -> document, history
```

```
.skewY(<ANGLE>) -> document, history
```

### Structure

Structure actions semantically change the contents of the SVG document.
#### Anchor Link

> [!WARNING]
> May cause SVG content-model violation.

Wraps each selected element in an [[anchor link element](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/a)](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/a). Adjacent selections will be grouped within the same link. Selection moved to links.

```
.anchorLink(<STRING>) -> history, document, selection
```

#### Group

> [!WARNING]
> May cause SVG content-model violation.

Wraps each selected element in a [[group element](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/g)](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/g). Adjacent selections will be grouped within the same element. Selection moved to groups.

```
.group() -> history, document, selection
```

#### Order

Moves the selected elements place within it's parent

##### Front

Moves the selected elements to be in front of all it's siblings.

```
.front() -> document, history
```

##### Push

Moves the selected elements to be in front of their next sibling.

```
.push() -> document, history
```

##### Pull

Moves the selected elements to be behind their previous sibling.

```
.pull() -> document, history
```

##### Back

Moves the selected elements to be behind all of it's siblings.

```
.back() -> document, history
```

#### Step

Moves the selected elements up or down the tree, unless it's at the root or leaf of the document, in which case it does nothing.

##### Step In

> [!WARNING]
> May cause SVG content-model violation.

Moves the selected element into the start of it's next sibling. Does nothing if it's the last child.

```
.stepIn() -> document, history
```

##### Step Out

> [!WARNING]
> May cause SVG content-model violation.

Moves the selected element up to be behind it's parent.

```
.stepOut() -> document, history
```

#### Append

> [!WARNING]
> May cause SVG content-model violation.

Move the selected elements to be the last child of the given allocation id.

```
.append(<ALLOCATION-ID>) -> document, history
```

#### Insert Before

> [!WARNING]
> May cause SVG content-model violation.

Move the selected elements before the given allocation id.

```
.insertBefore(<ALLOCATION-ID>) -> document, history
```

### State

#### Forget

> [!CAUTION]
> This will destroy the OXVG's history, and should only be used when done with actions to produce a clean SVG.

Removes all `oxvg` prefixed and unknown data from the document.

```
.forget() -> state
```

#### Select

Selects elements in the document by some given query selector by setting `oxvg:selected` on each element and setting `oxvg:state > oxvg:selections`.

```
.select(<STRING|ALLOCATION-ID>) -> history, selection
```

#### Deselect

Deselects elements by allocation id. Deselects all if list is empty

```
.deselect(...<ALLOCATION-ID>) -> history, selection
```