# Welcome to the compiler wiki!

簡単な処理をコンパイルできるようなシンプルなコンパイラを作成し、機能をだんだん充実させる

## To Do

* トークンの取得

* 構文解析

* コード生成

* 最適化

## 処理の流れ

**プリプロセッサ**

* コメントの削除

* ファイルのインクルード

* マクロの処理

**コンパイラ**

* 構文を確認

* アセンブリコードの出力

**アセンブラ**

* アセンブリコードを機械語に変換

**リンカ**

* バイナリコードを実行可能ファイルにする

## Memo

代入文の処理(変数の宣言と同時に行われる場合も)

予約語(void, char, short, int, long, float, double)から始まったら

* 関数宣言

* プロトタイプ宣言

* 変数宣言(ブロックの範囲: Local OR Global scope)

* キャスト？(文の途中)

になる

### 関数、トークン

next_token関数からnext_token_subを呼び出す

next_token_sub関数では連続する文字を一定の規則で分離し、トークンの種類を設定する

next_token関数では返されたトークンをC言語で扱うトークンにし、種類を再設定して返す

例)
ファイルの中身が"-123"の時、

next_token_sub関数では"-", "123"と呼び出されるたびに2つのトークンを返すが、

next_token関数ではCで扱う"-123"という値にし、種類を符号あり定数に設定して返す動作をする

### 変数

宣言された変数の管理

保持すべき情報としては

* スコープ

* 値

* 型

* 名前

変数は構造体に保持

変数を管理するリスト、双方向リスト、名前順

配列で管理するようにした

### 書式

* プロトタイプ宣言

(void | char | short | int | long | float | double) (SYMBOL) ('(') ( *** ) (')') ;

* 関数定義

(void | char | short | int | long | float | double) (SYMBOL) ('(') ( *** ) (')') ('{') ( *** ) ('}')

* 変数定義

(void | char | short | int | long | float | double) (SYMBOL) ;

* 変数宣言＆代入（初期化）

(void | char | short | int | long | float | double) (SYMBOL) ('=') (NUMBER) ;
