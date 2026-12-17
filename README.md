# numstat

[![test](https://github.com/takuma926/numstat/actions/workflows/test.yml/badge.svg)](https://github.com/takuma926/numstat/actions/workflows/test.yml)

標準入力から受け取った数値の統計量（件数、合計、平均、最小値、最大値）を計算して、標準出力に表示するプログラムです。オプション引数を指定することで、シェルスクリプトやパイプライン処理に適した単一の統計値のみを出力することも可能です。

## インストールと実行方法

リポジトリをクローンして実行権限を付与することで、利用できます。

```
$ git clone [https://github.com/takuma926/numstat.git](https://github.com/takuma926/numstat.git)
$ cd numstat
$ chmod +x numstat
```

## 使用方法

標準入力から改行区切りで数値を読み込みます。デフォルトでは、`件数 合計 平均 最小値 最大値` の順でスペース区切りで出力します。

```
$ seq 5 | ./numstat
5 15 3 1 5
```

### オプション指定による値の出力

他のコマンドへ結果を渡す場合などに、特定の統計量のみを数値として出力できます。

| オプション | 説明 |
| :--- | :--- |
| `-s`, `--sum` | 合計値のみを出力する |
| `-m`, `--mean` | 平均値のみを出力する |
| `-c`, `--count` | データ件数のみを出力する |
| `--min` | 最小値のみを出力する |
| `--max` | 最大値のみを出力する |

使用例（合計値のみを出力）：

```
$ seq 5 | ./numstat -s
15
```

### エラー時の動作

数値以外の文字列や空の入力が渡された場合、標準エラー出力にメッセージを出し、終了ステータス `1` で終了します。

```
$ echo "あ" | ./numstat
Error: Invalid input 'あ'
$ echo$?
1
```

```
$ echo "" | ./numstat
Error: No numeric input provided
$ echo$?
1
```

## 動作要件

* **OS:** Ubuntu 22.04 LTS / 24.04 LTS
* **Python:** 3.10 / 3.11 / 3.12 / 3.13 / 3.14

## テスト

GitHub Actions を利用して、対応する全 Python バージョンでの自動テストを実施しています。ローカル環境では、以下のコマンドでテストできます。

```bash
$ bash ./test.bash
OK
```

## ライセンス

* このソフトウェアパッケージは、3条項BSDライセンス（BSD 3-Clause License）の下、再頒布および使用が許可されます。
* このパッケージのコードやテストスクリプトは、下記のスライド（CC BY-SA 4.0 by Taro Suzuki）のものを参考に作成しています。
* https://github.com/tarolab-cit/lectures/tree/main/robosys2026
* © 2026 Suzuki Takuma
