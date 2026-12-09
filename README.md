# winhandles
[![日本語](https://img.shields.io/badge/lang-日本語-red)](README.md)
[![English](https://img.shields.io/badge/lang-English-blue)](README.en.md)
[![Release](https://img.shields.io/github/v/release/aviscaerulea/winhandles)](https://github.com/aviscaerulea/winhandles/releases/latest)
[![License](https://img.shields.io/github/license/aviscaerulea/winhandles)](LICENSE)
[![Build](https://github.com/aviscaerulea/winhandles/actions/workflows/release.yml/badge.svg)](https://github.com/aviscaerulea/winhandles/actions/workflows/release.yml)

Windows のシステム全体のハンドル消費量をプロセス別に調査してレポートする CLI ツール。
タスクマネージャの「ハンドル数」が異常に増えたとき、原因プロセスの特定に使います。

## 機能

- プロセス別の集計：システム全体のハンドルをプロセス別に集計し、消費量の多い順に表示する
- 型別の内訳：プロセスごとに File、Process、Event などの型別の件数を表示する
- プロセスの詳細：PID を指定したとき、そのプロセスのハンドルをオブジェクト名つきで表示する
- System プロセスの分析：PID 4 を指定したとき、File ハンドルをパス別に集計してドライバの原因を探る
- 出力の保存：結果をファイルやパイプへリダイレクトして、保存や他のツールへの受け渡しができる

## インストール

### 動作要件

- Windows 10/11（x64）
- 管理者権限が必要（非管理者権限では `--help` のみ表示可能で、その他はエラー終了）

### 手順

#### リリースの ZIP から

[リリースページ](https://github.com/aviscaerulea/winhandles/releases/latest)から `winhandles-<バージョン>-x64.zip` をダウンロードします。
展開した `winhandles.exe` を任意のディレクトリへ置きます。
そのディレクトリを PATH へ追加します。

#### Scoop から

```
scoop bucket add aviscaerulea https://github.com/aviscaerulea/scoop-bucket
scoop install aviscaerulea/winhandles
```

## 使い方

```
winhandles [オプション]

オプション：
  --top N    上位 N プロセスを表示（デフォルト：20）
  --all      全プロセスを表示
  --pid PID  指定 PID のハンドル詳細を表示
             （PID 4 指定時はドライバ別内訳も表示）
  --help     ヘルプを表示
```

### 基本的な使用例

```
# 上位 20 プロセスを表示
winhandles

# 上位 50 プロセスを表示
winhandles --top 50

# 全プロセスを表示
winhandles --all

# PID 1234 の詳細を表示
winhandles --pid 1234

# System プロセスのドライバ別内訳を表示
winhandles --pid 4

# 全プロセスの結果をファイルへ保存
winhandles --all > handles.txt
```

## 制限事項

- 名前付きパイプなど一部のハンドルは、名前を取得できないと一覧に出ない（`--pid 4` では `<名前なし・タイムアウト>` の行に数える）
- 保護されたプロセスはハンドルを複製できないため、`--pid` で指定しても型別の件数だけを表示する
