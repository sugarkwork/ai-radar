---
name: "Nano Bananary"
genre: "image-gen"
url: "https://github.com/ZHO-ZHO-ZHO/Nano-Bananary"
repo: "ZHO-ZHO-ZHO/Nano-Bananary"
license: "unknown"
stars: 1849
language: "TypeScript"
created: "2025-09-05"
updated: "2025-09-16"
forks: 310
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 104
archived: false
flags: ["unverified"]
risk_notes: "動画生成や各生成機能の実用性・再現性は独立確認していない。Gemini APIの対象モデル、料金、利用上限、キー以外のアカウント条件はREADMEから確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xclayo/status/2131847110299455746"]
fetched_at: "2026-12-27T09:27:36.488653+00:00"
---

# Nano Bananary

## 出来ること

- Gemini APIを使って画像を生成・編集するアプリ。READMEは、生成画像を次の編集の入力に使う連続編集、画像の局所選択、履歴からの再利用、比較表示、動画生成を紹介している。動画生成を含む効果や品質は作者の説明であり、独立検証されていない。

## 目的・背景

- 提示された用法から画像生成・編集を進め、出力を次の操作へつなげるアプリとして公開されている。

## 依存関係

- READMEのローカル実行手順ではNode.jsとnpm依存パッケージを使用し、Gemini APIキーを設定する。

## 実行条件

- Node.jsを用意し、依存関係を`npm install`で導入する。`.env.local`に`GEMINI_API_KEY`を設定して`npm run dev`を実行する。READMEはAPIの対象モデルや追加のアカウント要件を示していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルでは、Node.jsを用意して`npm install`を実行し、`.env.local`にGemini APIキーを設定してから`npm run dev`を実行する。READMEに記載された画像操作は、用法を選び、画像をアップロードし、生成または局所選択を行い、出力を次の用法へ送る流れ。

## 変更履歴

- 2026-12-27: 初回登録
