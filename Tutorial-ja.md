[English](Tutorial) | 日本語

練習用のリポジトリを使って、vim-jin で履歴を読むところから書き換えるところまでを一通りたどるチュートリアルです。各手順で、押すキーと、そのとき見えるものを書いています。すべての機能の説明は `:help jin` にあります。

## 始める前に

jj 0.46 と Git、それに Neovim 0.10 以降か、`+lua` 付きの Vim 9.0.0067 以降が必要です。vim-jin は、お好みのプラグインマネージャで入れてください。

練習用のリポジトリを [vim-jin-test](https://github.com/lambdalisue/vim-jin-test) で作ります。

```sh
git clone https://github.com/lambdalisue/vim-jin-test
cd vim-jin-test
./setup.sh
cd playground/repo
nvim +JinLog            # または vim +JinLog
```

このスクリプトは、誰が動かしても change ID まで同じリポジトリを作ります。そのため、このページでは change を ID で名指しします。手順の途中で思わぬ状態になったら、`=u` で直前の操作を取り消せます。最初からやり直すときは、`playground` を消して `./setup.sh` をもう一度動かしてください。

vim-jin の view のキーは、どれも次の決まりに沿っていて、カーソルを動かすキーはありません。

| キー | 働き |
| --- | --- |
| `<CR>` | その view が主に使われる操作 |
| `<S-CR>` か `<C-CR>` | その次によく使われる操作 |
| `o` ＋文字 | 行が指すものを、このウィンドウで開く（`O` ＋文字なら分割して開く） |
| `=` ＋文字 | リポジトリを書き換える |
| `x`、`X` | change に mark を付ける、mark をすべて外す |
| `yy`、`YY` | change ID、commit ID を yank する |
| `a`、`.`、`?` | action を名前で選ぶ、それを繰り返す、その view の action を一覧する |

どの view でも、`?` を押すとその view でできることが分かります。

## 1. log を読む

`:JinLog` は、あなたの log テンプレートのまま `jj log` を表示します。一番上が working copy の `@`（`nlrtlrxv`）で、その下に `kmkuslsw`（`topic`）、`znkkpsqq`、`royxmykx` と、親の change が順に並びます。脇にある `tlkvzzqu` は、フランス語と日本語の挨拶を merge した change で、衝突を抱えているので `×` が付いています。

1. `kmkuslsw` の行のどこかにカーソルを置きます。その change の行がまとめて強調され、カーソルがその change の上にあることが分かります。
2. `<CR>` を押します。`jj show` で、その change の説明文と diff が開きます。
3. `<C-o>` で戻り、同じ change の上で `<S-CR>`（か `<C-CR>`）を押します。今度は diff だけが開きます。
4. log に戻り、`os` を押すとこのウィンドウで、`Os` を押すと分割したウィンドウで、その change が開きます。

## 2. diff からファイルへたどる

`kmkuslsw` の diff で、次を試します。

1. 足された行 `def goodbye(name):` にカーソルを置いて `<CR>` を押します。その change の時点の `hello.py` が、その行で開きます（`:JinFile`）。
2. show の view では、`op` と `oc` で、その change の親と子へ移れます。

## 3. ファイルの履歴を読む

1. `:JinFile hello.py` で、working copy の時点のファイルが開きます。
2. `<CR>` を押すと、各行の前に、その行を書いた change が並びます（`:JinAnnotate`）。本文は Python としてハイライトされたままです。
3. `def shout(name):` の行で `<CR>` を押すと、その行を書いた change `royxmykx` が開きます。
4. `<C-o>` で戻り、同じ行で `<S-CR>` を押すと、その change の親の時点の annotate に、同じ行番号のまま移ります。繰り返し押すと、その行に手を入れた change を遡っていけます。
5. ファイルの view では、`ol` で `hello.py` に手を入れた change の log が開きます。

## 4. change が書き換えられた経緯を見る

`kmkuslsw` は、説明文を3回書き直し、中身を1回書き換えてあります。

1. log の `kmkuslsw` の上で `oe` を押すと、`:JinEvolog` がその版の一覧を出します。
2. 版の上で `<CR>` を押すと、`jj interdiff` が、1つ前の版との違いを説明文も含めて表示します。ファイルも説明文も変わっていない版では、灰色の注記でそう伝えます。
3. `<S-CR>` を押すと、その版そのものが開きます。

## 5. リポジトリに何が行われたかを見る

1. `:JinOpLog` は、すべての操作を新しい順に並べます。
2. 操作の上で `<CR>` を押すと、その操作で何が変わったかが開きます（`jj op show`）。そこに並ぶ change も `<CR>` で開けます。
3. 操作の上で `<S-CR>` を押すと、その操作の直後の log が開きます。この view はその時点に留まり、書き換える操作は受け付けません。

## 6. working copy を見る

1. `:JinStatus` は、working copy の変更を並べます。`TODO.md` が追加され、`hello.py` が変更されています。カーソルのある行が強調されます。
2. `hello.py` の上で `<CR>` を押すとその diff が、`of` を押すとファイルそのものが開きます。

## 7. 説明文を書き、commit する

1. log の working copy `nlrtlrxv` の上で `=d` を押すと、jj の下書きが入った説明文バッファが開きます。
2. 1行目に `feat: ask how they are` と書いて `:w` します。説明文が付き、読み直された log にも表示されます。
3. log のどこかで `=c` を押すと、working copy を commit するためのバッファが開きます。説明文を書いて `:w` すると、working copy は新しい空の change へ移ります。

バッファを開いている間に、エージェントなどが説明文を書き換えていた場合、`:w` は上書きせずにそう伝えます。`:e!` で読み直せます。

## 8. change の並びを組み替える

2つの change を相手に取る操作では、mark でもう一方を指します。

1. `royxmykx`（feat: greet loudly）の上で `x` を押します。その change の行が、リポジトリのどの view でも mark 付きで表示されます。
2. `znkkpsqq`（docs: add notes）の上で `=s` を押すと、mark を付けた change に squash されます。両方の説明文は残ります。jj が成功すると mark は外れます。
3. `=u` を押して確認に答えると、取り消せます。
4. `uyznsvlq`（feat: greet in French）に `x` で mark を付け、`kmkuslsw` の上で `=r` を押します。`kmkuslsw` が、その上に載った working copy ごと、mark を付けた change の上へ rebase されます。`=u` で取り消せます。
5. `:JinArrange` は、change の並びを新しい順に1行1件で並べます。行を入れ替えて（`dd` と `p` など）`:w` すると、その順に change が rebase されます。`=u` は rebase を1回ずつ取り消します。まとめて戻すときは、`:JinOpLog` で並べ替える前の操作の上で `=R` を押します。

このほか、`=n` で上に新しい change を作り（mark があれば merge になります）、`=e` で change を working copy にし、`=a` で確認のうえ change を捨てられます。`rebase:after` や `new:before` などの残りの操作は、`a` で一覧できます。

## 9. エディタで change を分ける

1. `kmkuslsw` の上で `=S` を押します。jj が vim-jin の diff editor で動き、その change が触れたファイルの一覧が開きます。
2. `hello.py` の上で `<CR>` を押すと、新しいタブに左右の版が diff モードで開きます。左は読み取り専用で、右が1つ目の change に入る内容です。
3. 右側を、change の一部だけが残るように書き換えて `:w` し、一覧に戻ります。
4. `ZZ` で jj に結果を渡し、`ZQ` で change を元のままにします。ファイルの上で `=h` を押すと左側を取り、その変更はどれも1つ目に入りません。

`=E` を押すと、同じ要領で change の diff を書き換えられます。`a` から選べる `squash:interactive` は、右側に残したものだけを squash します。

## 10. 衝突を解消する

1. `:JinConflicts` は、衝突を抱えた change を並べます。ここでは merge の `tlkvzzqu` です。
2. その上で `=m` を押します。jj が vim-jin の merge tool で動き、`C hello.py` という一覧が開きます。
3. その上で `<CR>` を押すと、タブが開きます。片方の挨拶が左、もう片方が右に並び、その間に jj の衝突マーカー入りのファイルが、書き換えられる形で開きます。
4. 真ん中の衝突の上で、`=h` で左側、`=l` で右側、`=o` で元の版、`=B` で両方を取れます。手で書き換えてもかまいません。
5. `:w` してから、一覧で `ZZ` を押します。merge の衝突が解けます。

## 11. ブックマークとワークスペース

1. `:JinBookmark` は、`origin` に push 済みで同期している `main` と、まだ push していない `topic` を並べます。
2. log で change に `x` で mark を付け、`topic` の上で `=M` を押すと、ブックマークが mark を付けた change へ移ります。`=x` でブックマークを消し、`=t` と `=T` でリモートのブックマークの追跡を始めたりやめたりできます。
3. `:JinWorkspace` は、`default` と `second` を並べます。`<CR>` を押すと、タブページのカレントディレクトリがそのワークスペースのルートに移ります。古くなったワークスペースは `=U` で更新できます。

## この先は

- コマンド、view、action、キーのすべてが `:help jin` にあります。
- どの action も、`<Plug>(jin-action-{name})` で好きなキーに割り当てられます。名前は view で `?` を押すと分かります。
- working copy の change や状態をステータスラインに出す部品は、`:help jin-components` にあります。
