[English](Tutorial) | 日本語

練習用リポジトリで、vim-jin を使った履歴の閲覧から書き換えまでを一通り試します。

## 準備

```sh
git clone https://github.com/lambdalisue/vim-jin-test
cd vim-jin-test
./setup.sh
cd playground/repo
nvim +JinLog            # または vim +JinLog
```

> [!NOTE]
> 必要なもの: jj 0.46、Git、Neovim 0.10+ または `+lua` 付き Vim 9.0.0067+
>
> Nerd Font がなければ `let g:jin_glyph_preset = 'unicode'`（または `'ascii'`）

> [!TIP]
> 失敗したら `=u` で取り消せます。最初からやり直すなら `playground` を消して `./setup.sh`。

<sub>`setup.sh` は change ID まで同じリポジトリを作るので、以下では change を ID で指します。</sub>

### キーの決まり

| キー | 働き |
| --- | --- |
| `<CR>` | その view の主な操作 |
| `<S-CR>` / `<C-CR>` | 次によく使う操作 |
| `o`＋文字 / `O`＋文字 | 開く / 分割して開く |
| `=`＋文字 | リポジトリを書き換える |
| `x` / `X` | mark を付ける / すべて外す |
| `yy` / `YY` | change ID / commit ID を yank |
| `K` | 詳細パネルを隠す / 出す |
| `]]` / `[[` | 次 / 前のまとまりへ |
| `a` / `.` / `?` | action を名前で選ぶ / 繰り返す / 一覧する |

迷ったら `?` で、その view でできることが一覧できます。

<sub>Vim でのキーの意味は変えていません（`a` `.` `?` を除く）。`o` `=` `x` は読み取り専用の view では本来使い道のないキーです。</sub>

## 1. log を読む

一番上が working copy の `nlrtlrxv`、その下に `kmkuslsw`（`topic`）、`znkkpsqq`、`royxmykx` と親が並びます。

![:JinLog と詳細パネル](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/01-log.png)

1. `kmkuslsw` にカーソル → 下端のパネルに説明文・ID・作者・変更ファイルなど
2. `K` → パネルを隠す / 出す
3. `]]` / `[[` → 次 / 前の change へ
4. `<CR>` → `jj show`（説明文＋diff）
5. `<C-o>` で戻って `<S-CR>` → diff だけ
6. `os` / `Os` → このウィンドウ / 分割で開く

> [!NOTE]
> `<S-CR>` が効かない端末では `<C-CR>` を。どちらも駄目なら同じ操作の `o` キー（log なら `od`）が使えます。

<sub>脇の `tlkvzzqu` はフランス語と日本語の挨拶を merge した change で、衝突を抱えているので `×` が付いています。</sub>

## 2. diff からファイルへ

`kmkuslsw` の diff で試します。

![diff の行を書いた change がパネルに出る](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/02-diff.png)

1. `def shout(name):` にカーソル → パネルにその行を書いた `royxmykx`
2. `def goodbye(name):` で `oc` → 子 `nlrtlrxv` の diff が同じ行で開く（`op` で親へ戻る）
3. `def goodbye(name):` で `<CR>` → その時点の `hello.py` がその行で開く（`:JinFile`）
4. `<C-o>` で diff に戻り、`]]` / `[[` → change の見出しとファイルの間を移動

## 3. ファイルの履歴を読む

1. `:JinFile hello.py` → working copy のファイル
2. `<CR>` → 各行にその行を書いた change が並ぶ（`:JinAnnotate`）
3. `def shout(name):` で `<CR>` → `royxmykx` が開く
4. `<C-o>` で戻って `<S-CR>` → 親の時点の annotate へ。繰り返すと遡れる
5. `ol` → `hello.py` に手を入れた change の log

![:JinAnnotate](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/03-annotate.png)

<sub>同じ change が書いた行はまとめて強調され、`]]` / `[[` でまとまりごとに移れます。遡りはファイルを追加した `qpvuntsm` で止まります。</sub>

merge の `tlkvzzqu` のように親が複数あるときは、遡る先を選びます。

1. `:JinFile -r tlkvzzqu hello.py` → 衝突マーカーごと開く
2. `op` → 親 `uyznsvlq` と `xtnwkqum` から選ぶ pick
3. `uyznsvlq` で `<CR>` → その時点の `hello.py`（`<S-CR>` なら change）

![親を選ぶ pick](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/04-pick.png)

<sub>子が複数あるときの `oc` も同じです。</sub>

## 4. change の書き換えの経緯

`kmkuslsw` は説明文を3回、中身を1回書き換えてあります。

1. log の `kmkuslsw` で `oe` → 版の一覧（`:JinEvolog`）
2. `<CR>` → 1つ前の版との差分（`jj interdiff`）
3. `<S-CR>` → その版そのもの

![:JinEvolog](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/05-evolog.png)

## 5. 操作の履歴

1. `:JinOpLog` → 操作の一覧（新しい順）
2. `<CR>` → その操作で何が変わったか（`jj op show`）
3. `<S-CR>` → その操作の直後の log

![:JinOpLog](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/06-oplog.png)

<sub>過去の log は読み取り専用で、書き換える操作は受け付けません。</sub>

## 6. working copy を見る

1. `:JinStatus` → 追加された `TODO.md` と変更された `hello.py`
2. `hello.py` で `<CR>` → diff、`of` → ファイル

![:JinStatus](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/07-status.png)

## 7. 説明文を書き、commit する

1. log の `nlrtlrxv` で `=d` → 説明文バッファ
2. `feat: ask how they are` と書いて `:w`
3. `=c` → commit 用バッファ。書いて `:w` すると新しい空の change へ

> [!NOTE]
> 開いている間に他所で説明文が書き換えられたら、`:w` は上書きせずに知らせます。`:e!` で読み直せます。

## 8. change を組み替える

相手の change は `x` で mark して指します。

1. `royxmykx` で `x` → mark
2. `znkkpsqq` で `=s` → mark した change へ squash
3. `=u` → 取り消し
4. `uyznsvlq` を `x` して `kmkuslsw` で `=r` → mark の上へ rebase
5. `:JinArrange` → 1行1 change。行を入れ替えて `:w` でその順に rebase

> [!TIP]
> ほかに `=n`（new、mark があれば merge）、`=e`（edit）、`=a`（abandon）。残りは `a` で一覧できます。

<sub>`:JinArrange` の後の `=u` は rebase を1回ずつ戻します。まとめて戻すなら `:JinOpLog` で並べ替え前の操作に `=R`。</sub>

## 9. change を分ける

1. `kmkuslsw` で `=S` → 触れたファイルの一覧
2. `hello.py` で `<CR>` → 新しいタブで左右の diff（右が1つ目の change に入る内容）
3. 右を書き換えて `:w`、一覧に戻る
4. `ZZ` → 確定、`ZQ` → 中止

![diff editor（左: 元、右: 1つ目の change）](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/10-split-diff.png)

<sub>一覧で `=h` を押すとそのファイルは左側を取り、変更は1つ目に入りません。`=E` で diff の編集、`a` の `squash:interactive` で部分 squash も同じ要領です。</sub>

## 10. 衝突を解消する

1. `:JinConflicts` → 衝突を抱えた `tlkvzzqu`
2. `=m` → `C hello.py` の一覧
3. `<CR>` → 左・右・真ん中（編集用）のタブ
4. 衝突の上で `=h` 左 / `=l` 右 / `=o` 元 / `=B` 両方
5. `:w` して一覧で `ZZ`

![merge tool（左・真ん中・右）](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/11-merge-diff.png)

## 11. ブックマークとワークスペース

- `:JinBookmark` → `main`（同期済み）と `topic`（未 push）
  - `=M` mark した change へ移動 / `=x` 削除 / `=t` `=T` 追跡の開始 / 終了

  ![:JinBookmark](https://raw.githubusercontent.com/wiki/lambdalisue/vim-jin/images/tutorial/12-bookmark.png)

- `:JinWorkspace` → `default` と `second`
  - `<CR>` タブの cwd をそのルートへ / `=U` 古くなったワークスペースを更新

## この先は

- すべては `:help jin`
- action は `<Plug>(jin-action-{name})` で好きなキーに割り当て可（名前は `?` で）
- 詳細パネルの初期状態・位置・高さ → `:help jin-detail`
- アイコン → `:help jin-glyphs`
- ステータスライン部品 → `:help jin-components`
