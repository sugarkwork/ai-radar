---
name: "SwarmUI"
genre: "image-gen"
url: "https://github.com/mcmonkeyprojects/SwarmUI"
repo: "mcmonkeyprojects/SwarmUI"
license: "MIT"
stars: 4930
language: "C#"
created: "2024-06-21"
updated: "2026-12-24"
forks: 511
open_issues: 154
commits_30d: 58
commit_cadence: "daily"
commits_90d: 100
size_kb: 41942
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2137222474534171017"]
fetched_at: "2026-12-27T23:29:24.380908+00:00"
---

# SwarmUI

## 出来ること

- 公式READMEでは、画像生成モデル（Krea 2、Stable Diffusion、Fluxなど）、動画モデル（MiniMax H3、Wan、LTX-2など）、一部の音声モデルを扱うモジュラー型Web UIと説明されています。初心者向けのGenerateタブや、Comfyの生グラフを扱うWorkflowタブ、画像エディタ、自動ワークフロー生成、Grid Generatorなども紹介されています。

## 目的・背景

- READMEによると、強力な機能を使いやすくし、高い性能と拡張性を重視する画像生成UIです。READMEはプロジェクトを「Almost-Release」と位置づけ、未実装の機能目標としてLLM支援プロンプトのネイティブ対応を挙げています。

## 依存関係

- OS別のREADME手順では、WindowsはGitと.NET 8 SDK、LinuxはGitとPython 3（pip・venvを含む環境）および.NET SDK、Apple silicon MacはHomebrew、.NET、Python 3.10〜3.12などを案内しています。導入方法やOSによって必要条件が異なります。

## 実行条件

- README記載の対象はWindows、Linux、Apple silicon搭載Macです。MacはMシリーズのみと明記されています。LinuxではPython 3.11または3.12を推奨し、3.10も動作する見込み、3.13は動く可能性がある一方、3.14以降は使わないよう案内しています。Windows 10ではGitと.NET 8 SDKの手動導入が必要な場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsは公式READMEからinstall-windows.batを保存して実行し、表示されるインストール画面の案内に従います。LinuxはGitとPython環境を用意してリポジトリを取得し、README記載のインストーラーまたは手動導入後に起動スクリプトを実行します。Apple silicon MacはREADME記載のHomebrew依存を用意し、リポジトリを取得して`./launch-macos.sh`を実行します。各OSの詳細なコマンドと注意点は公式READMEを参照してください。

## 変更履歴

- 2026-12-27: 初回登録
