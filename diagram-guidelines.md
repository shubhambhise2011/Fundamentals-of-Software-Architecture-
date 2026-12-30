# Diagram guidelines

Simple rules for drawing architecture diagrams that people can read at a glance. These are my notes on the diagramming guidelines in *Fundamentals of Software Architecture* by Mark Richards and Neal Ford. The small example pictures are not from the book.

| Guideline | Remember |
| --- | --- |
| [Titles](#titles) | Name every element. |
| [Lines](#lines) | **Solid** is synchronous. **Dotted** is asynchronous. |
| [Shapes](#shapes) | Pick a set of shapes and keep to it. |
| [Labels](#labels) | Leave nothing to guess. |
| [Colour](#colour) | Use it to tell things apart. |

## Titles

![Untitled boxes compared with titled boxes](images/diagram-guidelines/titles.svg)

- Give every element a title, unless your audience already knows it very well.
- Keep each title close to the thing it names. Rotating the text, like "Purchase" above, helps with this and saves space.

## Lines

![Arrow directions, and solid and dotted lines](images/diagram-guidelines/lines.svg)

- Make lines thick enough to see clearly.
- If a line shows information moving, add arrowheads to show whether it goes one way or both ways.
- Different arrowheads can mean different things. Use each one the same way every time.

> [!IMPORTANT]
> Architecture diagrams have few general standards, but this is one of them: a **solid** line almost always means **synchronous** communication, and a **dotted** line means **asynchronous** communication.

## Shapes

![3D box, rectangle, and cylinder with their meanings](images/diagram-guidelines/shapes.svg)

- Formal modelling languages have standard shapes, but software development as a whole does not.
- Most architects build their own set. Sometimes a whole organization adopts one as its shared language.

> [!TIP]
> The authors usually keep to three: a **3D box** for something deployable, a **rectangle** for a container, and a **cylinder** for a database.

## Labels

![A bare line compared with a labelled one](images/diagram-guidelines/labels.svg)

- Label every item in the diagram.
- This matters most wherever a reader could take something in more than one way.

## Colour

![Boxes in one colour compared with boxes coloured by group](images/diagram-guidelines/colour.svg)

- Architects often use too little colour. Books were printed in black and white for years, and people got used to diagrams that looked the same.
- The authors still prefer a single colour, and add more when it helps to tell one thing from another.
- Shades work too. In the microservices example, the book uses shades of gray to show which parts belong together (Figure 19-6, repeated as Figure 23-3).
