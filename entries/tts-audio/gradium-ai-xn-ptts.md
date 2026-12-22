---
name: "Phonon (ptts)"
genre: "tts-audio"
url: "https://github.com/gradium-ai/xn-ptts"
repo: "gradium-ai/xn-ptts"
license: "Apache-2.0"
stars: 659
language: "Rust"
created: "2026-05-03"
updated: "2026-12-22"
forks: 87
open_issues: 24
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5332
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2122581753449845217"]
fetched_at: "2026-12-22T16:11:24.499378+00:00"
---

# Phonon (ptts)

## 出来ること

- 公式READMEはPhononを、端末上やローカルサービスで使えるテキスト音声合成ランタイムとして説明しています。CLI、Python、ブラウザー、Swift、Android、Rust、C向けの統合方法が案内されています。READMEによると、日本語を含む15言語に対応します。

## 目的・背景

- 公式READMEでは、クラウドへの往復なしに音声を使うオフラインアシスタント、アクセシビリティツール、インタラクティブな体験を用途として挙げています。

## 依存関係

- READMEはランタイムがRust製で、PyTorchを必要としないと説明しています。CLIの例ではuvを使用します。統合先や配布形態ごとに必要条件が異なるため、各ガイドを参照してください。

## 実行条件

- READMEの統合一覧によると、デスクトップCLIはLinux x64/ARM64、macOS Apple silicon/Intel、Windows x64向けの配布物があります。Python版はCPython 3.9以降向けwheelが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のuvコマンドでWAVファイルを生成します:

```sh
uvx ptts --lang en "Hello from Phonon." -o speech.wav
```

初回実行時に既定モデルをダウンロードしてキャッシュするとREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録
