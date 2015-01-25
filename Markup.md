The Hum markup notation is _derived_ from a wiki markup notation. 
The biggest difference is that wiki markup does not typically provide data-driven forms and tables.
An additional difference is that Hum markup provides a (crude) means to layout a screen.

```hum
A markup line may occur within a view or a dialog vignette response.

In those contexts, a mark-up line is a line that does not begin with a period.
(Lines that begin with a period contain instructions to be exectuted by the dialog agent or rendering engine.)
The content of the line will be rendered when the view or response is rendered. 

Hum mark-up uses the following notations:

Outline Mark-Up:  (outlines are indicated by a line that begins with a specific special character.)

! a level one heading
!! a level two heading -- an so on up to level 5.

- a bullet at first level of outline
-- a bullet at second level of outline -- an so on up to 5 levels 
--- a bullet at third level of outline 

Note that a line that begins with three underscores (___) indicates a horizontal rule (or a splitter).

# a numbered outlline - first level
## a numbered outline - second level -- and so on up to 5 levels.

Text Emphasis:

  Text substrings may be emphasized by surrounding the substring as follows:
    *bold*
    ~italic~
    _underline_

Widget Mark-Up:
 [widget] -- a widget is enclosed in square brackets. Widgets are used in interactive contexts.
 [[button]] -- a button is a widget. The dialog speech-act intended must be defined in a following instruction.
 [a] -- a widget containing a single character indicates a check-box. 
        The intended action must be defined in a following instruction.
 (a) -- a radio button. The intended action must be defined in a following instruction.
 [type: string ] -- The type indicates the rendering intended. 
                    Example: [range: utilization ] might render as a meter, or bar, or spinner, 
                    depending on the rendering engine and its style rules.

Widget Actions:
  [attribute] -- The widget names an attribute. The current value (if any) of the attribute is rendered.
                 The rendering provides an appropriate widget depending on the type of the attribute.
                 For example, a category may be rendered with a pull-down list, text with a text-area, 
                 date with a date selector.
  [page: title] -- The internal page with the given title is linked.
  [link: blah blah | URI ] -- "blah blah" is displayed. The URI links to an external resource.
  [pane: title] -- The Hum view frame with the matching title will be rendered at this position. 
                   More elaborate layouts are achieved by placing panes within panes.

Tables:  (These are used to list the content of an entity's collection attributes.)

  The columns of the table are indicated by attribute names separated by pipe '|' characters.
  Here is an example where an order entity has a list attribute called order-lines.

. Table of order-lines.
| catalog-id | description | quantity | unit-price | 


%%%%%%%%%%%%%%% Summary %%%%%%%%%%%%%%%%%%%%%%%%%%
 . Known widget types include 
 . . [page:  TITLE ] -- Link to local page (a la wiki)
 . . [link: TITLE | URL] -- Link to a remote page given by the URL/URI
 . . [pane: TITLE] -- Insert given pane
 . . [range: LB - UB ] -- Provide a slider or similar device on input; a progress bar on output.
 . Attribute types with specific rendering should eventually include 
 . . [category] [text] [date] [email] -- HTML5 can handle directly
 . . [measure] -- accept and validate quantity, unit-of-measure, plus-or-minus
 . . [collection] -- display a table (attrubutes are ordered as seen in Dictionary statements)
```