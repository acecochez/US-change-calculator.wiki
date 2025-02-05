# Welcome to the US-change-calculator wiki!

This project is part of the _"JavaScript Algorithms & Data Structures"_ certification by [freeCodeCamp.org](freeCodeCamp.org) It calculates whether the user can afford an _item_, determines the necessary _change_, and checks if the _cash register_ has the correct denominations to return it. As transactions occur, the available _change_ updates, and once all _change_ is used up, the _register_ closes. All code includes comments, please refer to them whilst reading documentation for an in-depth understanding.

## Web page
The `HTML` file structures the layout of the _cash register_ by setting up a simple interface for calculating _change_ when purchasing an _item_. It includes a header `<h1>` and description `<p>` explaining the tool, a _cash register_ section that displays the _item_ price, and an `<input>` field where users can enter an amount of _money_. A `<button>` is provided to process the transaction, and a results area shows the _change_ due. Additional elements, such as the _cash drawer_ display, update dynamically to reflect the available _coins_ and _notes_. The layout is responsive, ensuring proper display across different screen sizes. The `<meta>` tag provides a responsive width to ensure usability on different screen sizes.

The functionality is handled by an external `JavaScript` file (`script.js`), while styling is managed via `CSS` (`styles.css`) which are linked in the `HTML`.

## Script & logic
The `JavaScript` file powers the _cash register_ by handling user interactions, calculating _change_, and updating the display. It defines the _item_ price and the _cash drawer_ contents, which include different _USD coins_ and _notes_. The script `listens` for user `input`, checks whether the entered amount is sufficient, and determines the _change_ due if overpayment occurs. It then verifies whether the register has the correct denominations to return the exact amount and updates the displayed _cash drawer_ accordingly. If all _change_ is given, the _register_ closes; if there isn’t enough _change_, it displays an `INSUFFICIENT_FUNDS` message.

The script dynamically updates the `HTML` elements, displaying the transaction results and modifying the available change in real-time. It formats output for readability, ensuring users can see the status of their transaction clearly. The program runs when the user `clicks` the "Purchase" button or presses the Enter key, making it interactive and easy to use.

## Stylesheet
The `CSS` file styles the page (the stylesheet), giving it a clean and structured appearance. The `background-color` is a muted green, while the main _cash register_ box is a darker green with white `color` text for contrast. The layout is centered with `margin`. The item _price_ display appears in a small light green box with a `font-weight` of bold. Both boxes have a `border` of `3px solid black` There is also an additional styling element `#pad` for extra padding on the page.

