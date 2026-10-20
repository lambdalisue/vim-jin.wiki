English | [日本語](Tutorial-ja)

Walk through vim-jin on a playground repository, from reading history to reshaping it.

## Setup

```sh
git clone https://github.com/lambdalisue/vim-jin-test
cd vim-jin-test
./setup.sh
cd playground/repo
jj config set --repo 'revset-aliases."immutable_heads()"' 'builtin_immutable_heads()'
nvim +JinLog            # or: vim +JinLog
```

> [!NOTE]
> In the practice repository, set `immutable_heads()` to the jj default.
> This lets you try the rewrite exercises from step 7 onward even if your user
> configuration protects changes by other authors. The setting applies only to
> the practice repository; `main` and its ancestors stay protected.

> [!NOTE]
> Requires jj 0.46, Git, and Neovim 0.10+ or Vim 9.0.0067+ with `+lua`.
>
> Without a Nerd Font: `let g:jin_glyph_preset = 'unicode'` (or `'ascii'`).

> [!TIP]
> `u` undoes a mistake (`<C-r>` redoes it). To start over, remove `playground` and run `./setup.sh` again.

<sub>`setup.sh` makes the same repository for everyone, down to its change IDs, so this page names changes by ID.</sub>

### Key rules

| Key | Does |
| --- | --- |
| `<CR>` | what the view is there for |
| `<S-CR>` / `<C-CR>` | the next most common thing |
| `<C-w><CR>` | what `<CR>` opens, in a split |
| `gf` / `gd` / `gp` / `gc` | go to the file / the diff / the parent / the child |
| `u` / `<C-r>` | undo / redo the latest operation |
| `x` / `X` | select a change as the other side / clear the selection |
| `yy` / `YY` | yank change IDs / commit IDs |
| `K` | hide / show the detail panel |
| `]]` / `[[` | next / previous block |
| `a` / `.` / `?` | pick an action by name / repeat it / list the view's actions |

When in doubt, press `?` to see what the view offers.

<sub>No key changes what it means in Vim, except `a`, `.` and `?`. `u` still undoes, and keys that edit text, such as `dd`, `cw` and `J`, get the jj operation closest to what they do to text.</sub>

## 1. Read the log

The working copy `nlrtlrxv` is at the top, then its ancestors `kmkuslsw` (`topic`), `znkkpsqq` and `royxmykx`.

![:JinLog and the detail panel](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/01-log.png)

1. Cursor on `kmkuslsw` → the panel at the bottom shows its description, IDs, author, files and more
2. `K` → hide / show the panel
3. `]]` / `[[` → next / previous change
4. `<CR>` → `jj show` (description + diff)
5. `<C-o>` back, then `<S-CR>` → the diff alone
6. `<C-o>` back to the log, then `<C-w><CR>` → `jj show` in a split

> [!NOTE]
> If your terminal does not pass `<S-CR>`, try `<C-CR>`. If neither works, `gd` opens the diff in the log too.

<sub>Off to the side, `tlkvzzqu` merges a French and a Japanese greeting; it holds a conflict, hence the `×`.</sub>

## 2. Follow a diff to the file

Press `<CR>` on `kmkuslsw` in `:JinLog` to open its diff, and try these there:

![The panel names the change that wrote the diff line](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/02-diff.png)

1. Cursor on `def shout(name):` → the panel names `royxmykx`, which wrote that line
2. `gc` on `def goodbye(name):` → the diff of the child `nlrtlrxv` opens at the same line
3. `gp` → back to the diff of the parent `kmkuslsw`
4. `<CR>` on `def goodbye(name):` → `hello.py` as of that change opens at that line (`:JinFile`)
5. `<C-o>` back to the diff, then `]]` / `[[` → move between the change header and its files

## 3. Read a file's history

1. `:JinFile hello.py` → the file in the working copy
2. `<S-CR>` → the log of the changes that touched `hello.py`
3. `<C-o>` back, then `<CR>` → each line shows the change that wrote it (`:JinAnnotate`)
4. `<CR>` on `def shout(name):` → `royxmykx` opens
5. `<C-o>` back, then `<S-CR>` → the annotation as of the parent. Repeat to walk back

![:JinAnnotate](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/03-annotate.png)

<sub>Lines one change wrote are highlighted together, and `]]` / `[[` jump between such runs. Walking back stops at `qpvuntsm`, which added the file.</sub>

When a change has several parents, like the merge `tlkvzzqu`, you pick where to go:

1. `:JinFile -r tlkvzzqu hello.py` → opens with its conflict markers
2. `gp` → a pick of the parents `uyznsvlq` and `xtnwkqum`
3. `<CR>` on `uyznsvlq` → `hello.py` as of that change (`<S-CR>`: the change itself)

![A pick of the parents](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/04-pick.png)

<sub>`gc` on a change with several children picks the same way.</sub>

## 4. See how a change was rewritten

`kmkuslsw` was described three times and edited once.

1. `a` on `kmkuslsw` in `:JinLog`, type `evolog` and `<CR>` → its versions (`:JinEvolog`)
2. `<CR>` on the line of `kmkuslsw/1` → how it differs from the version before (`jj interdiff`): `bye` became `goodbye`
3. `<C-o>` back, then `<S-CR>` → the version itself

![:JinEvolog](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/05-evolog.png)

<sub>`<CR>` on the top version shows only the words added to the description, " to a name", in color.</sub>

## 5. See what was done to the repository

1. `:JinOpLog` → every operation, newest first
2. `<CR>` → what the operation changed (`jj op show`)
3. `<C-o>` back, then `<S-CR>` → the log right after the operation

![:JinOpLog](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/06-oplog.png)

<sub>A log of the past is read-only and refuses to change anything.</sub>

## 6. Look at the working copy

1. `:JinStatus` → `TODO.md` added, `hello.py` modified
2. `<CR>` on `hello.py` → its diff
3. `<C-o>` back, then `gf` → the file

![:JinStatus](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/07-status.png)

## 7. Describe and commit

1. `cw` on `nlrtlrxv` in `:JinLog` → a description buffer
2. Write `feat: ask how they are` on the first line, `:w`, then `<C-o>` back to the log
3. `cc` → a buffer to commit. `:w` closes it and brings back the log: the working copy has moved on to a new, empty change

> [!WARNING]
> The description buffer opens in the log's window. `:wq` quits Vim; `:w`, then `<C-o>` back.

> [!NOTE]
> If something else rewrote the description while your buffer was open, `:w` says so instead of overwriting it. `:e!` reads it again.

## 8. Reshape the line of changes

In the log, select the other change with `x`.

1. `x` on `royxmykx` → selected
2. `J` on `znkkpsqq` → squashed into the selected change
3. `u` → undone
4. `x` on `uyznsvlq`, then `a` on `kmkuslsw`, type `rebase` and `<CR>` → rebased onto the selected change (it conflicts)
5. `u` → undone
6. `:JinArrange` → one change per line. `ddp` on `znkkpsqq` swaps it with `royxmykx`; `:w` rebases into that order. `<C-o>` back

> [!TIP]
> Also `o` / `O` (a new change below / above), `i` (edit), `dd` (abandon) and `p` / `P` (move the selected change in after / before). `a` reaches every action without a key.

<sub>After `:JinArrange`, `u` undoes one rebase at a time. To take it all back, choose `restore` with `a` in `:JinOpLog` on the operation before.</sub>

## 9. Split a change

1. `gS` on `kmkuslsw` in the log → a list of the files it touches, at the bottom
2. `<CR>` on `hello.py` → a new tab of three panes: BEFORE (the parent), RESULT (what goes into the first change) and AFTER (the change as it is)
3. In RESULT, the middle one, delete the two lines of `def goodbye(name):` and `:w` → the tab closes, back to the list
4. `:w` in the list → done (`:q`: cancel). The log shows `kmkuslsw` as two changes

![The diff editor (BEFORE, RESULT, AFTER)](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/10-split-diff.png)

<sub>In RESULT, `dol` / `dor` take a hunk from BEFORE / AFTER. `dol` on a file in the list takes the left side, so none of its change goes first. `diffedit` from `a` edits a diff, and `squash:interactive` squashes part of a change, the same way.</sub>

## 10. Resolve a conflict

1. `:JinConflicts` → `tlkvzzqu`, in conflict
2. `<S-CR>` → a list with `C hello.py`, at the bottom
3. `<CR>` → a tab of three panes: LEFT, OUTPUT to edit, and RIGHT
4. Put the cursor on the `<<<<<<<` line in the middle, then take one: `dol` left / `dor` right / `dob` base / `doa` both
5. `:w` → back to the list, then `:w` again
r("![The merge tool (left, middle, right)]", "![The merge tool (LEFT, OUTPUT, RIGHT)]");

![The merge tool (left, middle, right)](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/11-merge-diff.png)

## 11. Bookmarks and workspaces

1. `:JinBookmark` → `main` (in sync) and `topic` (not pushed)
2. `x` on `nlrtlrxv` in `:JinLog`, then `a` on `topic` in `:JinBookmark`, type `move` and `<CR>` → `topic` moves to `nlrtlrxv`
3. `:JinWorkspace` → `default` and `second`. `<CR>` on `second` → the tab's directory moves to its root

![:JinBookmark](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/12-bookmark.png)

<sub>Also `dd` deletes a bookmark. Tracking a remote one (`track` / `untrack`) and updating a stale workspace (`update-stale`) are under `a`.</sub>

## Where to go next

- Everything: `:help jin`
- Map any action with `<Plug>(jin-action-{name})` (`?` lists the names)
- Detail panel start state, position and height → `:help jin-detail`
- Icons → `:help jin-glyphs`
- Statusline components → `:help jin-components`
