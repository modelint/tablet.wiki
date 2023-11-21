Any given Drawing Type specifies the kinds of text or graphical Elements that might be drawn on it. Each kind of Element is defined as an Asset. A `class name` might be an Asset defined for the drawing type `Executable UML Class Diagram` fore example. A `solid dot` might be an Asset defined for an `Executable UML State Machine Diagram`. The Asset abstraction makes it possible to define the various presentation characteristics such as font size or color fill that can be used to render any associated Elements defined by that Asset. Thus, all `class names` with the same Presentation will be rendered with a common style.

### Identifiers

1.  Name + Drawing type

### Attributes

#### Asset Name
This is a singleton, so any value is fine.

Type: Asset Name, based on Name

#### Presentation
Same as **Presentation.Name**

#### Drawing type
Same as **Drawing Type.Name**

#### Size
The extent of a rectangular drawing area expressed in points.

Type: Rect Size

