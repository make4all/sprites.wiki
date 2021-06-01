# Understanding SPRITEs

The SPRITEs addon for Google Chrome developed by researchers from the [Make4All group](https://make4all.org/) at the [University of Washington](http://www.washington.edu/) is a research product based on exploration of interaction techniques to make table navigation more efficient. Simply put, the SPRITEs mode is a table exploration mode, when enabled, maps the rows of a table to the top rows of a user's keyboard (keys 1-equals) and maps the collumn corresponding to a row to the keys on the left-hand side of a keyboard (`, tab, capslock, shift and control). This page contains details of the implementation of the addon and should help you get started working on the codebase.

# Gestures

Activating Sprites mode: NVDA+SHIFT+T

Note that once Sprites mode is activated, all existing gestures from NVDA will be disabled until the user quits Sprites mode with Escape, and only the keys defined below can be activated:

* Table exploration:
    * For switching columns: keys 1 to 9 and -, =
    * For switching rows: keys `, tab, capslock, left shift, and left control
    * For announcing row number: r
    * For announcing column number: c
    * For announcing both: b
* search
    * Activating search mode: F
    * Jumping between search results (if any): up arrow and down arrow
    * Exiting search (when in search mode): Escape
* misc
    * Exiting Sprites mode (when not in search mode): Escape
    * Interrupt speech: right shift, right control

