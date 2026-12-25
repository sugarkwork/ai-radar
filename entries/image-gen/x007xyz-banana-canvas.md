---
name: "Banana Canvas"
genre: "image-gen"
url: "https://github.com/x007xyz/banana-canvas"
flags: ["unverified"]
risk_notes: "機能と効果は作者の説明に基づく。Nano Banana 3のAPI対応、透明出力、マスク外の画素保持の保証、API料金・利用上限は未確認。ライセンスはREADMEに記載がなく、利用・再配布条件は不明。 GitHub APIでライセンスを確認できていません。"
repo: "x007xyz/banana-canvas"
stars: 9
forks: 3
open_issues: 0
size_kb: 9294
language: "TypeScript"
created: "2026-12-10"
updated: "2026-12-10"
archived: false
license: "unknown"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133381669033844963"]
fetched_at: "2026-12-25T07:46:29.414122+00:00"
---

# Banana Canvas

## 出来ること

- 作者によると、無限キャンバス上で画像生成、透明素材生成、複数箇所への描画注釈による編集、ブラシや投げ縄を使った局所再描画ができる。画像のレイヤー分解、深度・法線マップを利用したぼかしと再照明、透明GIFの作成、SVG編集も紹介されている。

## 目的・背景

- LeaferJSのベクター編集機能とGemini Interactions APIを組み合わせ、画像生成から編集、素材配置までを同じキャンバスで扱う制作環境。

## 依存関係

- READMEではReact 19、LeaferJS、Tailwind CSS、shadcn/ui、Gemini Interactions APIを使用すると説明されている。依存パッケージはpnpm installで導入する。

## 実行条件

- ローカルのAPI代理サービスとWeb開発サーバーを起動する。README記載のポートは8797と5180。実APIの利用にはGemini APIキーを設定する。キーがない場合はMockモードで画面操作を試せるとされる。対応OS、Node.jsとpnpmの必要バージョンはREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリのルートでpnpm installを実行する。
2. banana-canvas/.envにGEMINI_API_KEYを設定する。
3. pnpm devで代理サービスとWebサーバーを起動する。
4. Web編集画面を開き、必要に応じてMockモードに切り替える。

## 変更履歴

- 2026-12-25: 初回登録
