# Welcome to the compiler wiki!

簡単な処理をコンパイルできるようなコンパイラを作成し、機能をだんだん充実させる

## To Do

* トークンの取得

* 構文解析

* コード生成

* 最適化

## Memo

代入文の処理(変数の宣言と同時に行われる場合も)

予約語(void, char, short, int, long, float, double)から始まったら

* 関数宣言

* プロトタイプ宣言

* 変数宣言(ブロックの範囲: Local OR Global scope)

* キャスト？(文の途中)

になる