Actions is in the RFC stage

# Overview

Actions are to be usable in a similar manner to InkScape’s actions, however it is strictly __not__ InkScapes actions, for the following reasons

- Inkscape uses a copyleft license, which is nice until it’s not for certain contexts. So no code will be based on InkScape’s source code.
- Inkscape actions are build for Inkscape, whereas our actions are intended for use by anyone wanting to make a vector editor
- Inkscape uses its own DSL, whereas we’d rather use a well known, embeddable scripting language
- Take inspiration from modern editors
  - Graphite is a vector editor that is procedural and reversible/non-destructive. We’d like actions to be the same

## Actions

An action is essentially a method which takes in some arguments and changes the state of the application. Actions are pure functions; the application is expected to take the result and update it's own state to send to the next action. 

### Action Types

#### Manipulation

#### State

#### UI

### Response Types

### Action Specifications

#### UI

UI actions take the state and produce some UI output to the user application

```rust
struct UIAction {
  content: String
}
```

##### Action list

Returns the list of actions and their specification.

- 🗂️ Type: UI
- 📥 Input: Nothing
- 🌟 Output: UIAction -> Dialog

##### Copy



#### Manipulation

Manipulation actions take the application state and a set of options as input to produce a new 

##### Clone

Creates a deep copy of the selected element and puts it after the selected element. Does not affect the current selection

- 🗂️ Type: UI
- 📥 Input: State
- 🌟 Output: State
- 🔃 Reversal: Removes element after selected element


## interface

- rpc
- bindings
- scripting
