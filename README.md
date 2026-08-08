# winhandles
[![日本語](https://img.shields.io/badge/lang-日本語-red)](README.md)
[![English](https://img.shields.io/badge/lang-English-blue)](README.en.md)
[![Release](https://img.shields.io/github/v/release/aviscaerulea/winhandles)](https://github.com/aviscaerulea/winhandles/releases/latest)
[![License](https://img.shields.io/github/license/aviscaerulea/winhandles)](LICENSE)
[![Build](https://github.com/aviscaerulea/winhandles/actions/workflows/release.yml/badge.svg)](https://github.com/aviscaerulea/winhandles/actions/workflows/release.yml)

Windows のシステム全体のハンドル消費量をプロセス別に調査してレポートする CLI ツール。
タスクマネージャの「ハンドル数」が異常に増えたとき、原因プロセスの特定に使います。

## 機能

- システム全体のハンドルをプロセス別に集計し、消費量の多い順に表示
- ハンドルの型別内訳（File、Key、Event、Thread 等）を表示
- 指定 PID のハンドルをオブジェクト名つきで詳細表示
- System プロセス（PID 4）のハンドルをパス別に分析してカーネルの原因を調査

## インストール

### 動作要件

- Windows 10/11（x64）
- 管理者権限が必要（非管理者権限では `--help` のみ表示可能で、その他はエラー終了）

### 手順

ビルド済みの `winhandles.exe` を任意のディレクトリへ配置します。次に PATH へ追加します。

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
```

## 制限事項

- 出力をファイルやパイプへリダイレクトすると内容が空になるため、コンソール画面で確認する
- 名前付きパイプなど特殊なハンドルは名前解決に時間がかかり、タイムアウトすると名前欄が空欄または `<timeout>` になる
- 一部のプロセスは権限を確保できず、警告を表示してハンドルを取得できないことがある

## ビルド

Visual Studio 2022 または Build Tools for Visual Studio 2022（x64）、Task（タスクランナー）、
PowerShell 7 が必要です。

```
task build
```

ビルド成果物を `out/winhandles.exe` へ出力します。
