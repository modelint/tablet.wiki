Any given Drawing Type specifies the kinds of text or graphical Elements that might be drawn on it. Each kind of Element is defined as an Asset. A `class name` might be an Asset defined for the drawing type `Executable UML Class Diagram` fore example. A `solid dot` might be an Asset defined for an `Executable UML State Machine Diagram`. The Asset abstraction makes it possible to define the various presentation characteristics such as font size or color fill that can be used to render any associated Elements defined by that Asset. Thus, all `class names` with the same Presentation will be rendered with a common style.

### Identifiers

1.  Name + Drawing type

### Attributes

#### Asset Name
A name that describes the usage or purpose of the Asset such as `class name compartment` (shape) or `state name` (text).

**Type:** Asset Name, based on Name

#### Form
An asset can be either a text or shape Asset.

**Type:** Text_Shape, enumeration of [ text | shape ]

