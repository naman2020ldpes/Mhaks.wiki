## Table of Contents for css 

1. [Body Styles](#body-styles)
   - [Font-family](#font-family)
   - [Background-color](#background-color)
   - [Padding](#padding)
   - [Transition](#transition)

2. [Heading Styles](#heading-styles)
   - [Text-align](#text-align)
   - [Color](#color)
   - [Text-shadow](#text-shadow)
   - [Font-size](#font-size)
   - [Margin-bottom](#margin-bottom)

3. [Table Styles](#table-styles)
   - [Width](#width)
   - [Border-collapse](#border-collapse)
   - [Margin-top](#margin-top)
   - [Box-shadow](#box-shadow)
   - [Background-color](#background-color)
   - [Border-radius](#border-radius)
   - [Overflow](#overflow)

   3.1. [Table Header and Cell Styles](#table-header-and-cell-styles)
   - [Border](#border)
   - [Padding](#padding)
   - [Text-align](#text-align)
   - [Font-size](#font-size)
   - [Position](#position)

   3.2. [Table Header Styles](#table-header-styles)
   - [Background-color](#background-color)
   - [Font-weight](#font-weight)
   - [Color](#color)
   - [Text-transform](#text-transform)
   - [Cursor](#cursor)

   3.3. [Table Data Cell Styles](#table-data-cell-styles)
   - [Color](#color)

4. [Animation Styles](#animation-styles)
   4.1. [Row Animation](#row-animation)
   - [Opacity](#opacity)
   - [Transform](#transform)
   - [Animation](#animation)

   4.2. [Slide-in Keyframes](#slide-in-keyframes)
   - [To](#to)

   4.3. [Skeleton Loading Animation](#skeleton-loading-animation)
   - [Background-color](#background-color)
   - [Animation](#animation)


## Body Styles

css

RunCopy code

`1body { 2  font-family: 'Arial', sans-serif; 3  background-color: #f0f0f0; 4  padding: 20px; 5  transition: background-color 0.3s ease; 6}`

* *   font-family: Sets the font of the body to Arial, with a fallback to sans-serif if Arial is unavailable.
* *   background-color: Applies a light gray background color (`#f0f0f0`) to the body.
* *   padding: Adds 20 pixels of padding around the body content for spacing.
* *   transition: Smoothly transitions the background color over 0.3 seconds when it changes.

## Heading Styles

css

RunCopy code

`1h1 { 2  text-align: center; 3  color: #333; 4  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.2); 5  font-size: 36px; 6  margin-bottom: 20px; 7}`

* *   text-align: Centers the text within the heading.
* *   color: Sets the text color to a dark gray (`#333`).
* *   text-shadow: Adds a subtle shadow effect to the text for depth.
* *   font-size: Defines the font size of the heading as 36 pixels.
* *   margin-bottom: Adds 20 pixels of space below the heading.

## Table Styles

css

RunCopy code

`1table { 2  width: 100%; 3  border-collapse: collapse; 4  margin-top: 20px; 5  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1); 6  background-color: #fff; 7  border-radius: 8px; 8  overflow: hidden; 9}`

* *   width: Sets the table to take up 100% of the available width.
* *   border-collapse: Collapses table borders into a single border for a cleaner look.
* *   margin-top: Adds 20 pixels of space above the table.
* *   box-shadow: Applies a subtle shadow around the table for a lifted effect.
* *   background-color: Sets the background color of the table to white.
* *   border-radius: Rounds the corners of the table with an 8-pixel radius.
* *   overflow: Hides any overflow content, ensuring a clean appearance.

### Table Header and Cell Styles

css

RunCopy code

`1th, td { 2  border: 1px solid #ddd; 3  padding: 15px; 4  text-align: left; 5  font-size: 16px; 6  position: relative; 7}`

* *   border: Adds a light gray border around each cell.
* *   padding: Provides 15 pixels of padding inside each cell for spacing.
* *   text-align: Aligns text to the left within the cells.
* *   font-size: Sets the font size of the text in the cells to 16 pixels.
* *   position: Sets the position to relative, allowing for absolute positioning of child elements if needed.

#### Table Header Styles

css

RunCopy code

`1th { 2  background-color: #f2f2f2; 3  font-weight: bold; 4  color: #333; 5  text-transform: uppercase; 6  cursor: pointer; 7}`

* *   background-color: Applies a light gray background to the header cells.
* *   font-weight: Makes the text bold for emphasis.
* *   color: Sets the text color to dark gray.
* *   text-transform: Transforms the text to uppercase for a uniform appearance.
* *   cursor: Changes the cursor to a pointer, indicating that the header is clickable.

#### Table Data Cell Styles

css

RunCopy code

`1td { 2  color: #666; 3}`

* *   color: Sets the text color of data cells to a medium gray (`#666`).

## Animation Styles

### Row Animation

css

RunCopy code

`1.row-animation { 2  opacity: 0; 3  transform: translateX(-100%); 4  animation: slide-in 0.5s ease forwards; 5}`

* *   opacity: Initially sets the opacity to 0, making the row invisible.
* *   transform: Moves the row off-screen to the left.
* *   animation: Applies the `slide-in` animation over 0.5 seconds, easing in and moving the row into view.

#### Slide-in Keyframes

css

RunCopy code

`1@keyframes slide-in { 2  to { 3    opacity: 1; 4    transform: translateX(0); 5  } 6}`

* *   to: Defines the final state of the animation, where the row is fully visible and in its original position.

### Skeleton Loading Animation

css

RunCopy code

`1.skeleton-row td { 2  background-color: #f0f0f0; 3  animation: pulse 1.5s infinite ease-in-out; 4}`

* *   background-color: Sets a light gray background for the skeleton loading effect.
* *   animation: Applies the `pulse` animation, which runs infinitely, creating a loading effect.