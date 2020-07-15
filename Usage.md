## Usage

### Getting Started

On running `dijo` at the command line, you are presented
with a blank screen. This is the `DAY` mode, analogous to
the `NORMAL` mode in Vim. In this mode, you may view stats
for every day of the current month. 

To start tracking habits, enter the command mode with `:`.
Use the `add` command to add a habit to begin tracking.
Currently, `dijo` supports two kinds of habits:

 - Bit: a true/false habit, ex.: Wake up early
 - Count: a countable habit, ex.: Glasses of water

 Say, I would like to track the number of French lessons I
 took on Duolingo, and I aim to do 5 lessons each day:

 ```
:add french count 5
       ^      ^   ^
       |      |   |
       |     type |
      name       goal
 ```

Go ahead and add a couple more habits the same way:

```
:add lifting bit
:add water count 8
```

To track your progress for the day:

 - focus the habit you want to track, (the focused habit is
   highlighted in bright white.
 - Hit `Enter` on the keyboard to increase the value, or
   `Backspace` to reduce it.

Check your weekly progress for a given habit by pressing `v`
on the keyboard, this is `WEEK` mode, and press `esc` to go
back to `DAY` mode. `Shift-v` is a shortcut to display
weekly progress for every habit.

Review your progress for previous months by pressing `[` on
the keyboard, sift through months with `[` and `]`.

### Automatically tracking habits

*Coming Soon*

### Diving deeper

`dijo` includes a Vim-like command mode, enter this mode by
pressing `:` (present only in the interactive mode). Valid
commands are:

 - edit
    * `add` (introduced previously)
    * `delete`
    * `edit`
 - navigation
    * `month-next`, `mnext`
    * `month-prev`, `mprev`
  - control
    * `quit`, `q`

Refer to the [Commands](./Commands.md) section for detailed
explanations of each command.

