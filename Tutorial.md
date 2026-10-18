English | [日本語](Tutorial-ja)

This tutorial walks through vim-jin on a playground repository, from reading
history to reshaping it. Each step names the keys to press and what you
should see. `:help jin` holds the full reference.

## Before you start

You need jj 0.46, Git, and Neovim 0.10+ or Vim 9.0.0067+ with `+lua`, with
vim-jin installed by any plugin manager.

The statusline of a view and its detail panel draw icons from a
[Nerd Font](https://www.nerdfonts.com/) (v3) by default. If the font of
your terminal or GUI is not one, choose plain Unicode symbols or ASCII
instead:

```vim
let g:jin_glyph_preset = 'unicode'  " or 'ascii'
```

Make the playground with
[vim-jin-test](https://github.com/lambdalisue/vim-jin-test):

```sh
git clone https://github.com/lambdalisue/vim-jin-test
cd vim-jin-test
./setup.sh
cd playground/repo
nvim +JinLog            # or: vim +JinLog
```

The script makes the same repository for everyone, down to its change IDs,
so this page can name them. If a step leaves the repository somewhere you did
not mean, `=u` undoes the last operation; to start over, remove `playground`
and run `./setup.sh` again.

Every vim-jin view follows a few rules for its keys, and none of them
changes what the key means in Vim: `o`, `=` and `x` would edit text, which a
view has no use for, while `yy` still yanks, `K` still looks up what is
under the cursor, `]]` still goes to the next section, and `<CR>` goes to
what the line names, as in the quickfix window. `a`, `.` and `?` are the
deliberate exceptions:

| Key | Does |
| --- | --- |
| `<CR>` | what the view is there for |
| `<S-CR>` or `<C-CR>` | the next most common thing |
| `o` + letter | open something in this window (`O` + letter: in a split) |
| `=` + letter | change the repository |
| `x`, `X` | mark a change, clear the marks |
| `yy`, `YY` | yank change IDs, commit IDs |
| `K` | hide or show the detail panel |
| `]]`, `[[` | go to the next or the previous block |
| `a`, `.`, `?` | pick an action by name, repeat it, list the view's actions |

Press `?` in any view to see what it offers.

## 1. Read the log

`:JinLog` shows `jj log`, in your own log template. The working copy `@`
(`nlrtlrxv`) is at the top, and its ancestors follow below it: `kmkuslsw`
(`topic`), `znkkpsqq`, then `royxmykx`; off to the side, `tlkvzzqu` merges
a French and a Japanese greeting, and is marked `×`: it holds a conflict.

1. Move the cursor anywhere in the lines of `kmkuslsw`. All its lines are
   highlighted: the cursor is on that change. The statusline names it, the
   part of its ID jj highlights in color.
2. A panel is docked at the bottom of the window. It tells more of the
   change than its lines do: its whole description, its change and commit
   IDs, its author and when, its bookmark `topic`, and the file it changes,
   `hello.py`, with the lines it adds and removes. Move the cursor to
   another change: the panel stays, and only what it tells changes.
3. Press `K`: the panel goes away in this window, whichever change or view
   it shows, until `K` again. "Press K to hide", at the bottom right of the
   panel, reminds you of the key.
4. Press `]]` and `[[`: the cursor goes to the next or the previous change,
   `3]]` three changes on, and `<C-o>` takes it back.
5. On `kmkuslsw`, press `<CR>`. The change opens with `jj show`: its
   description and diff.
6. Press `<C-o>` to come back, then `<S-CR>` (or `<C-CR>`) on the same
   change: only its diff opens.
7. Back in the log, press `os` to show the change in this window, or `Os` to
   show it in a split.

Some terminals do not tell Shift+Enter or Ctrl+Enter from Enter, or are set
up to send something else for them, such as Esc and then CR; the view then
gets `<CR>`, not `<S-CR>`. vim-jin maps both `<S-CR>` and `<C-CR>`, as a
terminal may pass on only one of them. If neither reaches Vim, the `o` key
of the same action does the same: `od` in the log.

## 2. Follow a diff to the file

In the diff of `kmkuslsw`:

1. Put the cursor on a line the change left as it was, `def shout(name):`.
   The panel tells the change that last wrote it, `royxmykx` (feat: greet
   loudly), and how many lines `hello.py` gained and lost. On the added line
   `def goodbye(name):` it tells `kmkuslsw` itself, which wrote that line.
2. On the added line `def goodbye(name):`, press `<CR>`. `hello.py` opens
   at that line, as it is in that change (`:JinFile`).
3. Come back with `<C-o>`, and press `oc` on the same line: the child of
   the change, the working copy `nlrtlrxv`, is shown, the cursor still on
   `def goodbye(name):` of `hello.py`. `op` goes to the parent the same way,
   back to `kmkuslsw`.
4. `]]` and `[[` go between the header of the change and its files.

## 3. Read a file's history

1. `:JinFile hello.py` opens the file as it is in the working copy.
2. Press `<CR>`: each line now shows the change that wrote it
   (`:JinAnnotate`). The text stays highlighted as Python, and the panel at
   the bottom tells what the change of the cursor line is about.
3. Put the cursor on the line `def shout(name):`. Every line `royxmykx`
   wrote is highlighted with it. `]]` and `[[` go from one run of lines one
   change wrote to the next.
4. On `def shout(name):`, press `<CR>`: the change that wrote it,
   `royxmykx`, opens.
5. Come back with `<C-o>`, and press `<S-CR>` on that line: the annotation
   moves to the parent of that change, on the same line number. Pressing it
   again and again walks back through the changes that touched the line,
   until `qpvuntsm`, which added the file: there it says so and stays.
6. In the file view, `ol` shows the log of the changes that touched
   `hello.py`.

A change with several parents has more than one way back. The merge
`tlkvzzqu` has two:

1. `:JinFile -r tlkvzzqu hello.py` opens the file as the merge holds it,
   conflict markers included.
2. Press `op`. A pick lists the two parents, `uyznsvlq` (feat: greet in
   French) and `xtnwkqum` (feat: greet in Japanese), as the log does.
3. On `uyznsvlq`, press `<CR>`: `hello.py` opens as it is in that change,
   on the line the cursor was on. `<S-CR>` in the pick shows the change
   instead. `oc` in an annotation of a change with several children picks
   the same way.

## 4. See how a change was rewritten

`kmkuslsw` was described three times and edited once.

1. In the log, on `kmkuslsw`, press `oe`. `:JinEvolog` lists its versions;
   the panel tells which operation made the one under the cursor, and by
   which command.
2. On a version, press `<CR>`: `jj interdiff` shows how it differs from the
   version before it, its description included. Where neither the files nor
   the description changed, a grey note says so.
3. `<S-CR>` shows the version itself.

## 5. See what was done to the repository

1. `:JinOpLog` lists every operation, newest first. The panel tells the
   command that ran the one under the cursor, and how many changes it
   added, rewrote and abandoned.
2. `<CR>` on an operation shows what it changed (`jj op show`); the changes
   it lists open with `<CR>` too.
3. `<S-CR>` on an operation shows the log as it was right after it. That
   view stays at that moment, and refuses to change anything.

## 6. Look at the working copy

1. `:JinStatus` lists what the working copy changes: `TODO.md` added,
   `hello.py` modified. The line under the cursor is highlighted, and on
   a file, the panel tells the lines it adds and removes.
2. `<CR>` on `hello.py` shows its diff; `of` opens the file itself.

## 7. Describe and commit

1. In the log, on the working copy `nlrtlrxv`, press `=d`. A description
   buffer opens with jj's own draft.
2. Write `feat: ask how they are` on the first line and `:w`. The
   description is set; the log, read again, shows it.
3. Press `=c` anywhere in the log: a buffer opens to commit the working
   copy. Write a description, `:w`, and the working copy moves on to a new,
   empty change.

If an agent rewrote the description while your buffer was open, `:w` says
so instead of overwriting it; `:e!` reads it again.

## 8. Reshape the line of changes

Marks name the other side of an action that takes two.

1. On `royxmykx` (feat: greet loudly), press `x`. Its lines are marked in
   every view of the repository.
2. On `znkkpsqq` (docs: add notes), press `=s`: it is squashed into the
   marked change, both descriptions kept. The mark goes away once jj
   succeeded.
3. Press `=u` and confirm, to undo it.
4. Mark `uyznsvlq` (feat: greet in French) with `x`, then on `kmkuslsw`
   press `=r`: it is rebased, with the working copy on top of it, onto the
   marked change. `=u` undoes it.
5. `:JinArrange` lists the line of changes, newest first, one per line.
   Move the lines into another order (`dd` and `p`), then `:w`: the
   changes are rebased into that order. `=u` undoes one rebase at a time;
   `:JinOpLog` and `=R` on the operation before take it all back.

`=n` creates a change on top (a merge, with marks), `=e` edits a change,
`=a` abandons one after asking, and `a` lists the rest, such as
`rebase:after` or `new:before`.

## 9. Split a change in the editor

1. On `kmkuslsw`, press `=S`. jj runs with vim-jin's diff editor, and a list
   of the files the change touches opens.
2. `<CR>` on `hello.py` opens its two sides in a new tab, in diff mode: the
   left read-only, the right what goes into the first change.
3. Edit the right side to keep only part of the change, `:w`, and go back to
   the list.
4. `ZZ` hands jj the result; `ZQ` leaves the change as it was. `=h` on a
   file takes the left side: none of its change goes first.

`=E` edits a change's diff the same way, and `squash:interactive`, from
`a`, squashes only what you leave on the right.

## 10. Resolve a conflict

1. `:JinConflicts` lists the changes in conflict: the merge `tlkvzzqu`.
2. Press `=m` on it. jj runs with vim-jin's merge tool, and a list with
   `C hello.py` opens.
3. `<CR>` on it opens a tab: one greeting on the left, the other on the
   right, and between them the file with jj's conflict markers, to edit.
4. In the middle, on the conflict, press `=h` to take the left side, `=l`
   the right, `=o` the base, or `=B` both. Or edit it by hand.
5. `:w`, then `ZZ` in the list. The merge is no longer in conflict.

## 11. Bookmarks and workspaces

1. `:JinBookmark` lists `main`, pushed to `origin` and in step with it, and
   `topic`, which is not pushed. The panel tells the change a bookmark
   points to, and how it stands against its remote.
2. Mark a change in the log with `x`, then on `topic` press `=M`: the
   bookmark moves to the marked change. `=x` deletes a bookmark, `=t` and
   `=T` track and untrack a remote one.
3. `:JinWorkspace` lists `default` and `second`. `<CR>` changes the tab
   page's directory to a workspace's root; `=U` updates one another
   workspace left stale.

## Where to go next

- `:help jin` covers every command, view, action and key.
- Map any action yourself with `<Plug>(jin-action-{name})`; `?` in a view
  lists the names.
- The detail panel starts hidden with `let g:jin_detail = v:false`, docks
  at the top, at the right, or out of the cursor's way with
  `g:jin_detail_position`, and takes as many rows, or as large a part of
  the window, as `g:jin_detail_height` says, or `g:jin_log_detail_height`
  and the like for one view; see `:help jin-detail`.
- Each glyph can be set on its own with `g:jin_glyphs`; `:help jin-glyphs`
  names them.
- A view draws its own statusline; `b:jin_title` holds the jj command of a
  buffer, for a statusline or a tabline of your own. Statusline
  components, such as the change and state of the working copy, are under
  `:help jin-components`.
