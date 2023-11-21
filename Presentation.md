A set of compatible visual styles including fonts, colors, border widths and so forth as appropriate to a given Drawing Type form a selectable Presentation. For example, an `Executable UML State Machine Diagram` might be drawn using certain fonts for state names and possibly different colors for transient and non-transient states. Alternatively, only black and white might be used with purple for a certain kind of connector in a diagnostic Presentation.

Let's say that you have a Drawing Type called `xUML state machine`. We know you can draw Assets on it such as `state compartment`, `transition name`, and `transition connector`. But we might want to draw a state machine using different themes. Maybe one theme involves all yellow states with blue transitions. Or another involves san serif fonts everywhere and thick border lines. Each such theme is defined as a Presentation. Same set of Assets, with them styled differently.

### Identifiers
1. Name

### Attributes

#### Name
A name describing the overall appearance and purpose of the Presentation such as `diagnostic connectors` or `normal` or `color coded states`.

**Type**: Presentation Name, based on Name