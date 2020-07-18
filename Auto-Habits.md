### Automatically tracking habits

`dijo` supports auto-trackable habits, that is, habits that
can be updated via scripts. Add an auto-habit to, say, track
your git commits:

 ```
:add commits 5 auto
 ```

You can control `dijo` externally by calling it with the
`-c` flag:

```shell
dijo -c "track-up commits"   # a +1 on today's count
dijo -c "track-down commits" # a -1 on today's count
```

Firsty, point `git` to your hooks directory (`~/.hooks` in
this case):

```toml
# contents of ~/.gitconfig

[core]
hooksPath = "/home/<username>/.hooks"
```

Create a file called `post-commit` in the `~/.hooks`
directory, with the following contents (you should run
`mkdir ~/.hooks` if it dosen't exist):

```
#! /usr/bin/env bash

dijo -c "track-up commits"
```

```shell
# make the post-commit script an executable

chmod +x ~/.hooks/post-commit
```

Voilà! Everytime you make a commit, `dijo` will
automatically track it under the `commits` habit.
