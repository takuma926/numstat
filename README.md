# numstat

標準入力から受け取った数値の統計量（件数、合計、平均、最小値、最大値）を計算して、標準出力に表示するプログラムです

## インストールと実行方法

リポジトリをクローンして実行権限を付与することで、利用できます。

```
$ git clone https://github.com/takuma926/numstat.git
$ cd numstat
$ chmod +x numstat
```

## 使用方法

標準入力から数値を読み込みます。デフォルトでは、件数、合計、平均、最小値、最大値の順でスペース区切りで出力します。

使用例：
```
seq 5 | ./numstat
```
実行結果：
```
5 15 3 1 5
```

## オプション指定による値の出力
他のコマンドへ結果を渡す場合などに、特定の統計量のみを数値として出力できます。
| オプション | 意味 |
| --- | --- |
| `-s`, `--sum` | 合計値のみを出力する |
| `-m`, `--mean` | 平均値のみを出力する |
| `-c`, `--count` | データ件数のみを出力する |
| `--min` | 最小値のみを出力する |
| `--max` | 最大値のみを出力する |

使用例（合計値のみを出力）：
```
$ seq 5 | ./numstat -s
```
実行結果：
```
15
```

### エラー時の動作

次の場合は、エラーメッセージを標準エラーに出力し、終了ステータス 1 で終わります。

- 入力が空だった場合
- 数値として解釈できない値が含まれていた場合（例: `echo abc | ./numstat`）

```
echo abc | ./numstat
```
実行結果（標準エラー）：
```
Error: Invalid input 'abc'
```

## テスト
GitHub Actions を利用して、プログラムのテストを自動実行します。

![test](https://github.com/takuma926/numstat/actions/workflows/test.yml/badge.svg)

ローカル環境では、以下のコマンドでテストできます。
```
bash ./test.bash
```

<<<<<<< HEAD
## オプション一覧

| オプション | 説明 |
| :--- | :--- |
| `-s`, `--sum` | 合計値のみを出力 |
| `-m`, `--mean` | 平均値のみを出力 |
| `-c`, `--count` | データ件数のみを出力 |
| `--min` | 最小値のみを出力 |
| `--max` | 最大値のみを出力 |

## エラーの出力例
数値以外の文字列や空の入力が渡された場合、標準エラー出力にメッセージを出して終了ステータス 1 で終了します。

```
$ echo "あ" | ./numstat
Error: Invalid input 'あ'
$ echo $?
1
```
```
$ echo "" | ./numstat
Error: No numeric input provided
$ echo $?
1
```

=======
>>>>>>> 48da83a0d160b498cd4b8b15d5a82bdc523c9526
## 動作要件

- Ubuntu Linux (24.04 LTS)
- Python 3

```
$ bash ./test.bash
OK
```

## ライセンス

<<<<<<< HEAD
このソフトウェアは、BSD 3-Clause License の下で公開されています。

SPDX-FileCopyrightText: 2026 Suzuki Takuma

SPDX-License-Identifier: BSD-3-Clause


=======
- このソフトウェアパッケージは、3条項BSDライセンスの下、再頒布および使用が許可されます。
- このパッケージのコードやテストスクリプトは、下記のスライド（CC BY-SA 4.0 by Taro Suzuki）のものを参考に作成しています。
  - https://github.com/tarolab-cit/lectures/tree/main/robosys2026
- © 2026 Suzuki Takuma
>>>>>>> 48da83a0d160b498cd4b8b15d5a82bdc523c9526
