# CLAUDE.md

## 開発環境

- Visual Studio 2022 または Build Tools for Visual Studio 2022（x64）
- Task（タスクランナー）
- PowerShell 7（pwsh.exe）

## ビルド方法

```
task build
```

ビルド成果物：`out/winhandles.exe`

クリーンビルド：

```
task
```

## テスト方法

管理者権限のコマンドプロンプトまたは PowerShell で実行する。

```
# 基本動作確認
out/winhandles.exe

# System プロセスのドライバ別内訳確認
out/winhandles.exe --pid 4
```

## 実装上の注意点

### NtQueryObject のデッドロック
`NtQueryObject(ObjectNameInformation)` は名前付きパイプや ALPC ポートに対して呼び出すとハングする。
`SafeQueryObjectName()` 関数でワーカースレッド + 150ms タイムアウトで保護している。
タイムアウト時は `TerminateThread` で回収し、`QueryNameCtx` はリーク（解放するとクラッシュする可能性があるため）。

### ObjectTypeIndex のキャッシュ
Windows バージョンによって型インデックスが変動するため、動的解決のみ。ハードコードは禁止。

### バッファサイズ
`EnumerateHandles()` は 4MB から開始し、`STATUS_INFO_LENGTH_MISMATCH` が返るたびに 2 倍に拡張する。
ハンドル数が 50 万を超える環境では 64MB 程度必要になる場合がある。

### ウィンドウレス CLI
`/SUBSYSTEM:WINDOWS /ENTRY:mainCRTStartup` でコンソールウィンドウなしのサブシステムとして
ビルドしているが、コンソールから実行した場合は通常通り stdout/stderr に出力される。
`BindStdStreams()` は、ファイルかパイプへリダイレクトされたストリームを引き継いだまま使い、
それ以外のストリームだけを親コンソールの `CONOUT$` へ開き直す。
`CONOUT$` を開けないとき（親がコンソールを持たないなど）は開き直さない。
`freopen_s` は開けなかったときも元のストリームを閉じ、閉じたストリームへの書き込みで CRT が
`0xC0000409`（無効パラメータ）で強制終了するためだ。

## 参考

- `README.md`：概要、使い方、制限事項
- `constitution.md`：プロジェクト全体で変えない原則（spec.md と CLAUDE.md より優先）
- `spec.md`：利用者から見た振る舞いの要件
