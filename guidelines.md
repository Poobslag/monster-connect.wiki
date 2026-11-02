# Wiki style

Titles and section headings use `Sentence case`. Capitalize headings like you would capitalize a sentence. Do not capitalize each letter, do not include ending punctuation.

Wiki URLs use `kebab-case`. All lower case, hyphens instead of spaces.

Link new wiki pages in [Home](https://github.com/Poobslag/monster-connect/wiki/) or a child of Home. If Home grows to have more than 20 links, reorganize it into a hierarchical structure.

# Code style

## General code structure

Code has a flat structure, early validation checks, and a single point of exit.

✔ Good:

``` swift
static func get_child_members(parent: Node, group: String) -> Array[Node]:
  if not parent:
    return []
  if not parent.is_inside_tree():
    return []
  
  var child_members: Array[Node] = []
  for member: Node in parent.get_tree().get_nodes_in_group(group):
    if parent.is_ancestor_of(member):
      child_members.append(member)
  return child_members
```

❌ Bad:

``` swift
static func get_child_members(parent: Node, group: String) -> Array[Node]:
  if parent:
    var child_members: Array[Node] = []
    for member: Node in parent.get_tree().get_nodes_in_group(group):
      if not parent.is_inside_tree():
        return child_members
      else:
        if parent.is_ancestor_of(member):
          child_members.append(member)
    return child_members
  else:
    return []
```

## GDScript (.gd)

Code follows the [GDScript style guide](https://docs.godotengine.org/en/stable/getting_started/scripting/gdscript/gdscript_styleguide.html) and [GDQuest best practices](https://www.gdquest.com/docs/guidelines/best-practices/godot-gdscript/).

A [delinter shell script](https://github.com/Poobslag/monster-connect/blob/main/delint.sh) is included in the project. This is run periodically to catch code which deviates from these guidelines.

### Standard guidelines

#### Code order

```
01. @tool
02. class_name
03. extends
04. ## docstring
```
```
05. signals
06. enums
07. constants
08. public static variables
09. private static variables
10. @export variables
11. public variables
12. private variables
13. public @onready variables
14. private @onready variables
```
```
15. optional built-in virtual _init method
16. optional built-in virtual _enter_tree method
17. built-in virtual _ready method
18. remaining built-in virtual methods
19. public methods
20. private methods
21. private signal receiver methods
22. public static methods
23. private static methods
24. subclasses
```

Some of these code ordering rules can be verified by running this series of [intellij code style regexes](uploads/80ee043a2260cc34c466cd6be0a20d0d/intellij-code-style-regexes.txt).

### Project-specific guidelines

Comments and code are wrapped at 120 characters.

Constants and export variables are public (not prefixed with an underscore.)

Short setters are written inline in the property declaration using `set(value)`. Single-line setters are inlined alongside the method declaration. Long setters use separate setter functions.

```swift
var goal_high: int:
	set(value): %Score.goal_high = value
	get(): return %Score.goal_high
```

Initializers follow the convention `func _init(init_foo: Type) -> void`.

Packed scenes follow the convention `@export var FooScene: PackedScene`, using upper-case and the suffix of 'Scene'.

Node groups are pluralized with snake case, such as `chat_choices` or `level_select_buttons`.

Scripts containing two or more nested classes separate them with a row of hyphens:
```swift
class SomeClass:
# snip

# -----------------------------------------------------------------------------

class SomeOtherClass:
```

Avoid the `:=` type operator unless the type is on the same line.

#### Comments

All public classes, fields and functions with a non-trivial description are documented. A 'trivial description' is one which can be discerned from the field's name or context. For example, a `Score.compute_score(level_stats: Dictionary)` would warrant a comment, but a `Score.add_score(score_delta: int)` function would not.

If a method includes any non-trivial parameters or return values, then all parameters/return values are documented as well.

Comments follow Godot 4.0's [documentation comment syntax](https://docs.godotengine.org/en/latest/tutorials/scripting/gdscript/gdscript_documentation_comments.html#gdscript-documentation-comments), prefixing each line with a double hash symbol `##`. Comments use Godot's BBCode annotations for linking things like methods and member variables.

Method and class comments are written in third person present tense, like `Removes the last character from a String`, not `Remove the last character...` or `Will remove the last character...`

```swift
## Here is an example description.[br]
## [br]
## The first line succinctly describes the method's purpose. It can be supplemented with a more detailed description
## afterwards. The description wraps if it is more than 120 characters long. This comment is long enough to wrap, so
## it is wrapped at 120 characters.
```

Array and Dictionary fields with nested types have their types documented. GDScript does not support nested types, so this is our replacement for it.
```swift
## Stores a list of inventory items, each with a name and quantity.[br]
## [br]
## [b]Keys:[/b] ([code]Dictionary[String, Variant][/code]) An inventory item with [code]name[/code] and
##     [code]quantity[/code] keys.
var inventory: Array[Dictionary]

## Maps moods to string chat prefixes (emoticons).[br]
## [br]
## [b]Values:[/b] ([code]Array[String][/code]) A list of string chat prefixes.
var _prefixes_by_mood: Dictionary[Creatures.Mood, Array] = {}
```

Code which mentions a Godot issue use the syntax `Godot #12345 (https://www.example.com/)`. For example:
```swift
# Workaround for Godot #40357 (https://github.com/godotengine/godot/issues/40357) to force the label to shrink to
# its minimum size. Otherwise, [ScoreParticles] will be positioned incorrectly if the text ever shrinks.
```

#### JSON data

When using JSON dictionaries, data is extracted with `json.get("foo", "default")`, not `json["foo"]` or `json.get("foo")` (unless null is an acceptable value.) Providing a sensible default means players won't get errors if the save format is changed slightly.

Objects which need to serialize/deserialize json use the following function names:

```swift
func from_json_string_array(json: Array[String]) -> void:
func from_json_dict(json: Dictionary[String, Variant]) -> void:
func to_json_dict() -> Dictionary[String, Variant]:
```

JSON keys and values use `snake_case` to separate words. This is for consistency with Python conventions. (GDScript is similar to Python.)

#### Appropriate get_node() use

Avoid calling `get_node` or using the `$Dollar/Sign/Operator` for the same node repeatedly. Use the `%Percent/Sign/Operator` or store the node in an onready field to avoid repetition and performance hits.

## Scene files (.tscn)

Nodes are UpperCamelCase.

## Shaders (.shader)

Shaders start with a documentation comment.

```shader
shader_type canvas_item;
/**
 * Paints the opaque parts of the texture with a flat color.
 */
```

## Shell scripts (.sh)

Shell scripts start with a documentation comment. If the shell script accepts parameters, this comment includes some example usage.

```bash
#!/bin/bash
################################################################################
# Analyzes code and assets for stylistic errors, correcting them or printing
# them to the console
#
# Usage:
#   delint.sh:
#     Analyze code for stylistic errors, printing them to the console
#   delint.sh -c, delint.sh --clean:
#     Correct simple errors which can be automatically corrected
```
