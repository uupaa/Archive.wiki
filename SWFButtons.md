# Buttons

Button characters in the SWF file format serve as interactive elements.
They can react programmatically to events that occur.
The most common event to handle is a simple click from the mouse,
but more complex events can be trapped as well.

## Button states

A button object can be displayed in one of three states: up, over, or down.

The up state is the default appearance of the button.
The up state is displayed when the SWF file starts playing,
and whenever the mouse is outside the button.
The over state is displayed when the mouse is moved inside the button.
This allows rollover or hover buttons in a SWF file.
The down state is the clicked appearance of the button.
It is displayed when the mouse is clicked inside the button.

A fourth state -the hit state- defines the active area of the button.
This is an invisible state and is never displayed.
It defines the area of the button that reacts to mouse clicks.
This hit area is not necessarily rectangular and need not reflect the visible shape of the button.

Each state is made up of a collection of instances of characters from the dictionary.
Each such instance is defined using a Button record, which, within a button definition, acts like a PlaceObject tag.
For the up, over, and down states, these characters are placed on the display list when the button enters that state.
For the hit-area state, these characters define the active area of the button.

The following is an example of a typical button and its four states.
The button is initially blue.
When the mouse is moved over the button, it changes to a purple color.
When the mouse is pressed inside the button, the shading changes to simulate a depressed button.
The fourth state -the hit area- is a simple rectangle.
Anything outside this shape is outside the button, and anything inside this shape is inside the button.

![](http://gyazo.com/e6eaa1b1ccccf385cb1e80ecc1a19bfb.png)

The SWF file format has no native support for radio buttons or check boxes.
There is no “checked” (selected) state, and buttons cannot “stick” down after the mouse is released.
In addition, there is no way to group buttons into mutually exclusive choices.
However, both of these behaviors can be simulated by using button actions.

## Button tracking

Button tracking refers to how a button behaves as it tracks the movement of the mouse.
A button object can track the mouse in one of two modes, as a push button or as a menu button.
If a push button is clicked, all mouse movement events are directed to the push button until the mouse button is released.
This is called capturing the mouse.
For example, if you click a push button and drag outside the button (without releasing),
the button changes to the over state, and the pointer remains a pointing hand.

Menu buttons do not capture the mouse.
If you click a menu button and drag outside,
the button changes to the up state, and the pointer reverts to an arrow.

## Events, state transitions, and actions

A button object can perform an action whenever a state transition occurs (that is, when the button changes from one state to another).
A state transition occurs in response to some event,
such as a mouse click, or mouse entering the button.
In the SWF file format, events are described as state transitions.
The following table shows possible state transitions and corresponding Flash Player events:

| State Transition      | Event     | Description   | Visual Effect |
|-----------------------|-----------|---------------|---------------|
| IdleToOverUp          | Roll Over | Mouse enters the hit area while the mouse button is up. | Button changes from up to over state. |
| OverUpToIdle          | Roll Out  | Mouse leaves the hit area while the mouse button is up. | Button changes from over to up state. |
| OverUpToOverDown      | Press     | Mouse button is pressed while the mouse is inside the hit area. | Button changes from over to down state. |
| OverDownToOverUp      | Release   | Mouse button is released while the mouse is inside the hit area. | Button changes from down to over state. |

The following transitions only apply when tracking Push buttons:

| State Transition      | Event     | Description   | Visual Effect |
|-----------------------|-----------|---------------|---------------|
| OutDownToOverDown     | Drag Over | Mouse is dragged inside the hit area while the mouse button is down. | Button changes from over to down state. |
| OverDownToOutDown     | Drag Out  | Mouse is dragged outside the hit area while the mouse button is down. | Button changes from down to over state. |
| OutDownToIdle         | ReleaseOutside | Mouse button is released outside the hit area while the mouse is captured. | Button changes from over to up state. |

The following transitions apply only when tracking Menu buttons:

| State Transition      | Event     | Description   | Visual Effect |
|-----------------------|-----------|---------------|---------------|
| IdleToOverDown        | Drag Over | Mouse is dragged inside the hit area while the mouse button is down. | Button changes from up to down state. |
| OverDownToIdle        | Drag Out  | Mouse is dragged outside the hit area while the mouse button is down. | Button changes from down to up state. |

Often button actions are performed only on OverDownToOverUp (when the mouse button is released),
but DefineButton2 allows actions to be triggered by any state transition.
A button object can perform any action supported by the SWF 3 actions (see “SWF 3 actions” on page 64).

# Button tags

## Buttonrecord

A button record defines a character to be displayed in one or more button states.
The ButtonState flags indicate which state (or states) the character belongs to.

A one-to-one relationship does not exist between button records and button states.
A single button record can apply to more than one button state (by setting multiple ButtonState flags),
and multiple button records can be present for any button state.

Each button record also includes a transformation matrix and depth (stacking-order) information.
These apply just as in a PlaceObject tag,
except that both pieces of information are relative to the button character itself.

SWF 8 and later supports the new ButtonHasBlendMode and ButtonHasFilterList fields to support blend modes and bitmap filters on buttons.
Flash Player 7 and earlier ignores these two fields.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| ButtonReserved            | UB[2]             | 1+  | Reserved bits; always 0 |
| ButtonHasBlendMode        | UB[1]             | 8+  | 0 = No blend mode; 1 = Has blend mode (SWF 8 and later only) |
| ButtonHasFilterList       | UB[1]             | 8+  | 0 = No filter list; 1 = Has filter list (SWF 8 and later only) |
| ButtonStateHitTest        | UB[1]             | 1+  | Present in hit test state |
| ButtonStateDown           | UB[1]             | 1+  | Present in down state |
| ButtonStateOver           | UB[1]             | 1+  | Present in over state |
| ButtonStateUp             | UB[1]             | 1+  | Present in up state |
| CharacterID               | UI16              | 1+  | ID of character to place |
| PlaceDepth                | UI16              | 1+  | Depth at which to place character |
| PlaceMatrix               | MATRIX            | 1+  | Transformation matrix for character placement |
| ColorTransform            | If within DefineButton2, CXFORMWITHALPHA | 1+ | Character color transform |
| FilterList                | If within DefineButton2 and ButtonHasFilterList = 1, FILTERLIST | 1+ | List of filters on this button |
| BlendMode                 | If within DefineButton2 and ButtonHasBlendMode = 1, UI8 | 1+ | 0 or 1 = normal; 2 = layer; 3 = multiply; 4 = screen; 5 = lighten; 6 = darken; 7 = difference; 8 = add; 9 = subtract; 10 = invert; 11 = alpha; 12 = erase; 13 = overlay; 14 = hardlight; Values 15 to 255 are reserved.

## DefineButton

The DefineButton tag defines a button character for later use by control tags such as PlaceObject.

DefineButton includes an array of Button records that represent the four button shapes:
an up character, a mouse-over character, a down character, and a hit-area character.
It is not necessary to define all four states, but at least one button record must be present.
For example, if the same button record defines both the up and over states,
only three button records are required to describe the button.

More than one button record per state is allowed.
If two button records refer to the same state,
both are displayed for that state.

DefineButton also includes an array of ACTIONRECORDs,
which are performed when the button is clicked and released (see “SWF 3 actions” on page 64).

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 1+  | TagType = 7 |
| ButtonId                  | UI16              | 1+  | ID for this character |
| Characters                | BUTTONRECORD[one or more] | 1+ | Characters that make up the button |
| CharacterEndFlag          | UI8               | 1+  | Must be 0 |
| Actions                   | ACTIONRECORD[zero or more] | 1+ | Actions to perform |
| ActionEndFlag             | UI8               | 1+  | Must be 0   |

## DefineButton2

DefineButton2 extends the capabilities of DefineButton by allowing any state transition to trigger actions.
The minimum file format version is SWF 3:

Starting with SWF 9, if the ActionScript3 field of the FileAttributes tag is 1,
there must be no BUTTONCONDACTION fields in the DefineButton2 tag.
ActionOffset must be 0.
This structure is not supported because it is not permitted to mix ActionScript 1/2 and ActionScript 3.0 code within the same SWF file.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 3+  | TagType = 34 |
| ButtonId                  | UI16              | 3+  | ID for this character |
| ReservedFlags             | UB[7]             | 3+  | Always 0    |
| TrackAsMenu               | UB[1]             | 3+  | 0 = track as normal button; 1 = track as menu button |
| ActionOffset              | UI16              | 3+  | Offset in bytes from start of this field to the first BUTTONCONDACTION, or 0 if no actions occur |
| Characters                | BUTTONRECORD [one or more] | 3+ | Characters that make up the button |
| CharacterEndFlag          | UI8               | 3+  | Must be 0 |
| Actions                   | BUTTONCONDACTION [zero or more] | 3+ | Actions to execute at particular button events |

The actions associated with DefineButton2 are specified as follows:

## BUTTONCONDACTION

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| CondActionSize            | UI16              | 3+  | Offset in bytes from start of this field to next BUTTONCONDACTION, or 0 if last action |
| CondIdleToOverDown        | UB[1]             | 3+  | Idle to OverDown |
| CondOutDownToIdle         | UB[1]             | 3+  | OutDown to Idle |
| CondOutDownToOverDown     | UB[1]             | 3+  | OutDown to OverDown |
| CondOverDownToOutDown     | UB[1]             | 3+  | OverDown to OutDown |
| CondOverDownToOverUp      | UB[1]             | 3+  | OverDown to OverUp  |
| CondOverUpToOverDown      | UB[1]             | 3+  | OverUp to OverDown  |
| CondOverUpToIdle          | UB[1]             | 3+  | OverUp to Idle      |
| CondIdleToOverUp          | UB[1]             | 3+  | Idle to OverUp      |
| CondKeyPress              | UB[7]             | 3   | SWF 4 or later: key codeOtherwise: always 0 |
| CondOverDownToIdle        | UB[1]             | 3+  | OverDown to Idle |
| Actions                   | ACTIONRECORD [zero or more] | 3+ | Actions to perform. See DoAction. |
| ActionEndFlag             | UI8               | 3+  | Must be 0 |


CondKeyPress valus

- 1 = left arrow
- 2 = right arrow
- 3 = home
- 4 = end
- 5 = insert
- 6 = delete
- 8 = backspace
- 13 = enter
- 14 = up arrow
- 15 = down arrow
- 16 = pageup
- 17 = page down
- 18 = tab
- 19 = escape
- 32 to 126: follows ASCII

For each event handler (each BUTTONCONDACTION),
one or more of the Cond bit fields should be filled in.
This specifies when the event handler should be executed.

CondKeyPress specifies a particular key to trap.
A CondKeyPress event handler is executed even if the button that it applies to does not have input focus.
For the 32 to 126 ASCII key codes, the key event that is trapped is composite it takes into account the effect of the Shift key.
To trap raw key events, corresponding directly to keys on the keyboard (including the modifier keys themselves),
use clip event handlers instead.

## DefineButtonCxform

DefineButtonCxform defines the color transform for each shape and text character in a button.
This is not used for DefineButton2, which includes its own CXFORM.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 2+  | TagType = 23 |
| ButtonId                  | UI16              | 2+  | Button ID for this information |
| ButtonColorTransform      | CXFORM            | 2+  | Character color transform |

## DefineButtonSound

The DefineButtonSound tag defines which sounds (if any) are played on state transitions.
The minimum file format version is SWF 2.

(訳: 省略)



















