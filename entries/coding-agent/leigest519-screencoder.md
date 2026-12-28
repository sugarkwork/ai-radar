---
name: "ScreenCoder"
genre: "coding-agent"
url: "https://github.com/leigest519/ScreenCoder"
repo: "leigest519/ScreenCoder"
license: "Apache-2.0"
stars: 3024
language: "Python"
created: "2025-07-28"
updated: "2026-09-15"
forks: 320
open_issues: 15
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 159203
archived: false
flags: ["unverified"]
risk_notes: "READMEが述べる生成品質や「production-ready」という評価は独立検証されていない。利用するモデル/APIの料金や利用条件はREADMEから確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xclayo/status/2131052747021566146"]
fetched_at: "2026-12-28T10:19:24.843666+00:00"
---

# ScreenCoder

## 出来ること

- READMEでは、スクリーンショットやデザイン案からHTML/CSSを生成し、生成後にカスタマイズできるUI-to-codeシステムと説明されています。README記載の処理には、ブロック検出、HTML生成、画像領域検出、UI要素検出、マッピング、画像置換があります。

## 目的・背景

- 画面デザインから編集可能なフロントエンドコードを作り、デザインと実装の間をつなぐことを目的としてREADMEで紹介されています。生成品質に関する説明はプロジェクト側の主張で、独立した検証結果は確認していません。

## 依存関係

- READMEはPython仮想環境を作成し、`pip install -r requirements.txt`で依存関係を導入する手順を案内しています。

## 実行条件

- README記載の手順ではPython環境が必要です。Doubao、Qwen、GPT、Geminiから生成モデルを選び、対応するAPIキーをプロジェクト直下のテキストファイルに設定します。モデルAPIの料金や各サービスの利用条件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneして仮想環境を作成し、`pip install -r requirements.txt`を実行します。`block_parsor.py`と`html_generator.py`でモデルを選び、対応するAPIキーを設定したうえで、READMEの簡易実行手順として`python main.py`を実行します。

## 変更履歴

- 2026-12-28: 初回登録
