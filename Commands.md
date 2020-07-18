### Keybinds

These are keybinds you can use at `DAY` or `WEEK` modes.
Some of them are dependent on the currently focused habit
and some are global. Those that are dependent on the
currently focused habit are marked with a **[f]**.

 - Motions:
    * `h` - move one cell to the left (aliases: `<Tab>`, `<Arrow-Left>`)
    * `j` - move one cell down (aliases: `<Arrow-Down>`)
    * `k` - move one cell up (alases: `<Arrow-Up>`)
    * `l` - move one cell to the right (aliases: `<Shift-Tab>`, `<Arrow-Right>`)

 - Editing
    * `d` - delete currently focused habit (subject to change)
    * `<Enter>` - increment the currently focused habit (aliases: `n`) **[f]**
    * `<Backspace>` - decrement the currently focused habit (aliases: `p`) **[f]**

 - Modes
    * `v` - enter `WEEK` mode for currently focused habit **[f]**
    * `V` - enter `WEEK` mode for all habits
    * `<Esc>` - return to `DAY` mode

 - Time Travel
    * `[` - shift viewport back by one month
    * `]` - shift viewport forward by one month
    * `}` - return to present

 - Control
    * `q` - save and quit 
    * `<Ctrl-c>` - quit without saving (subject to change)

### Commands

Enter the command mode with `:`. Type out a command and
press `<Enter>` on the keyboard to execute it. Most commands
have 'aliases', or short forms.

*Coming soon: error reporting on invalid commands*

 - Add (subject to change):
    * Inputs: name of habit, optional daily goal
    * Usage: `add <habit-name> [goal]`
    * Example: `:add french 5`
    * Aliases: `a`

 - Delete:
    * Inputs: name of habit to delete
    * Usage: `delete <habit-name>`
    * Example: `:delete water`
    * Aliases: `d`

 - Month motions:
    * Inputs: None
    * Usage: `month-prev`, `month-next`
    * Example: `month-prev`
    * Aliases: `mprev`, `mnext`

 - Quit:
    * Inputs: None
    * Usage: `quit`
    * Example: `quit`
    * Aliases: `q`
