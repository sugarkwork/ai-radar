---
name: "UnMold"
genre: "prompt-design"
url: "https://github.com/Aaaaq-as/UnMold"
repo: "Aaaaq-as/UnMold"
flags: ["unverified"]
risk_notes: "実験結果と効果の数値はREADMEに記載された作者側の報告で、独立した再現確認はしていません。READMEが示す0.2.1の詳細な対応環境や、MITライセンス以外の素材・参照画像の利用条件は不明です。"
stars: 67
forks: 22
open_issues: 0
size_kb: 3144
language: "HTML"
created: "2026-12-25"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Karloeb0/status/2138958413279162571"]
fetched_at: "2027-01-01T20:08:43.530777+00:00"
---

# UnMold

## 出来ること

- 参照画像や過去作品から、最大7件の確認可能な視覚ルール（KEEP）を抽出し、再利用を避ける要素（KILL）を作品ごとに記録する。4軸の類似チェックと、制約・データの正確さ・レンダー確認を分けた監査手順を提示する。Webページ、スライド、ポスター、SNSカード、モーション・ストーリーボードを対象としてREADMEが説明している。

## 目的・背景

- 作者は、参照の見た目を保ちながらレイアウトをそのまま複製する問題と、シリーズ内で過去作品の構成や細部を再利用する問題への対処を目的として説明している。README記載の比較実験ではUnMold使用時の評価結果が報告されているが、これは作者側の報告であり独立実測ではない。

## 依存関係

- READMEによると、ランタイムスクリプト、外部パッケージ、バックグラウンドサービスは不要。

## 実行条件

- READMEはAntigravity、Codex、Claude Code、Cursorなどのエージェント環境を例示し、スキルフォルダーを各環境のスキルディレクトリへコピーする方法を案内している。環境ごとの詳しい対応条件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの案内に従い、リポジトリ内のskills/unmoldフォルダー（references/とagents/を含む）を利用するエージェント環境のスキルディレクトリへコピーする。インストール後は、README記載の例のように「$unmold」で参照画像のTaste DNA抽出や既存作品との監査を依頼する。

## 変更履歴

- 2027-01-01: 初回登録
