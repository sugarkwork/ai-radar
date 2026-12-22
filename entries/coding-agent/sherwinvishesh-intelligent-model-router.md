---
name: "Intelligent Model Router"
genre: "coding-agent"
url: "https://github.com/sherwinvishesh/Intelligent-Model-Router"
repo: "sherwinvishesh/Intelligent-Model-Router"
flags: ["unverified"]
risk_notes: "READMEにある費用削減率、品質、分類精度、処理時間などは作者の説明で、独立検証されていません。README記載の初回約840 MBダウンロードやAPI利用時のトークン課金などの条件は、環境や提供元の現行条件で確認してください。"
stars: 1111
forks: 157
open_issues: 3
size_kb: 21890
language: "Python"
created: "2026-11-25"
updated: "2026-12-15"
archived: false
license: "Apache-2.0"
commits_30d: 95
commits_90d: 95
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134321610035282382"]
fetched_at: "2026-12-21T18:19:34.265770+00:00"
---

# Intelligent Model Router

## 出来ること

- READMEによると、小型モデルでプロンプトの種類と難易度を判定し、設定したモデルへ振り分けます。Claude Code、OpenAI API互換ツール、コマンドライン、Pythonから利用でき、モデルの固定やルール設定、shadow modeも説明されています。分類や費用削減などの効果はREADME上の作者説明で、独立検証はありません。

## 目的・背景

- READMEは、すべてのプロンプトに高価なモデルを使う代わりに、簡単な依頼を低価格モデルへ振り分けて費用を抑える目的を掲げています。掲載されている削減率や品質に関する数値は作者の主張です。

## 依存関係

- README記載ではPython 3.11以上が必要です。既定のIMR-MODEL利用ではモデルを一度ダウンロード（約840 MB）します。代替のスコアリング先としてjev by TypeSafeまたはOpenAI Decisions APIが挙げられ、各プロンプトが送信されトークン単位で課金されると説明されています。

## 実行条件

- READMEではmacOS、Linux、Windowsに対応し、CPUで動作可能、NVIDIA GPUまたはMac GPUでスコアリングが高速になると説明されています。LinuxでNVIDIA GPUがない場合は、PyTorchのCPUビルドを追加インデックスからインストールする手順が示されています。自然言語の対応範囲はREADME抜粋から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのClaude Code向け手順：
```sh
pip install intelligent-model-router
imr setup
imr claude
```
`imr setup`でスコアリング方式やルーティング設定などを選びます。READMEによると、既定のローカルモデルは無料で、代替スコアリングAPIはプロンプトを送信しトークン課金されます。

## 変更履歴

- 2026-12-22: 初回登録
