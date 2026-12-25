---
name: "TypeWords"
genre: "other"
url: "https://github.com/zyronon/TypeWords"
repo: "zyronon/TypeWords"
license: "GPL-3.0"
stars: 12794
language: "Vue"
created: "2023-08-03"
updated: "2026-12-16"
forks: 1557
open_issues: 75
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 11
size_kb: 20264
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明は作者による記載で、学習効果は独立検証されていません。内蔵語彙ライブラリは公式サイトのみとREADMEに記載されています。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123678731088859289"]
fetched_at: "2026-12-25T14:14:01.121465+00:00"
---

# TypeWords

## 出来ること

- 単語練習は追従入力、ディクテーション、セルフテスト、記憶からのスペル入力に対応。スマートモードは記憶曲線に基づいて学習語を算出し、ディクテーションで復習するとREADMEに記載されています。発音記号、米英音声、例文、熟語、類義語、語根、語源、誤答統計も提供。英文練習では記事の追加・インポート、翻訳と二言語比較、文ごとの入力や音声再生に対応するとされています。

## 目的・背景

- キー入力を通じた英単語・英文の練習ツール。単語帳を眺めて暗記する方式とは異なる練習体験を提供するとREADMEで紹介されています。効果の独立検証はありません。

## 依存関係

- READMEではNuxt製で、Node.js環境が必要とされています。依存パッケージはpnpm installで導入する手順です。

## 実行条件

- Node.jsを用意し、リポジトリを浅くcloneした後、ルートで pnpm install、pnpm run dev を実行します。pnpm run generate でビルドできます。READMEはGitHubのDownload ZIPでは正常に動作しないと案内しています。ローカル保存で単独動作し、端末間の切り替えには手動バックアップが必要との記載があります。

対応言語: READMEは英語学習向けと説明し、内蔵語彙としてCET-4/6、GMAT、GRE、IELTS、SAT、TOEFL等を列挙。利用者が入力・出力できる自然言語の対応範囲は明記されていません。（出典: https://github.com/zyronon/TypeWords）
日本語対応: 日本語のREADME翻訳はありますが、練習機能が日本語入力・出力に対応するかはREADMEで確認できません。（出典: https://github.com/zyronon/TypeWords）

## 最短手順

- 1. Node.jsをインストールする。
2. `git clone --depth 1 https://github.com/zyronon/TypeWords.git` で取得する。
3. プロジェクトのルートで `pnpm install` を実行する。
4. `pnpm run dev` を実行し、表示されたローカルアドレスをブラウザーで開く。

## 変更履歴

- 2026-12-25: 初回登録
