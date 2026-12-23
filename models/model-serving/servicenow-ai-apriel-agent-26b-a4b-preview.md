---
name: "Apriel-Agent-26B-A4B-Preview"
genre: "model-serving"
url: "https://huggingface.co/ServiceNow-AI/Apriel-Agent-26B-A4B-Preview"
model: "ServiceNow-AI/Apriel-Agent-26B-A4B-Preview"
license: "mit"
flags: ["unverified"]
risk_notes: "投稿者の「4Kで約53～59GiB」「64GB VRAM向け」という推算・適合性は公式資料で確認できず、実行環境での必要VRAMも未確認。カードはBF16重みと最新Transformers対応を記載するが、具体的なVRAM要件やセットアップ手順は示していない。日本語対応の範囲も不明。"
downloads: 904
likes: 42
created: "2026-11-16"
updated: "2026-12-17"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ren_ai_coach/status/2135524701619327309"]
fetched_at: "2026-12-23T00:06:29.053821+00:00"
---

# Apriel-Agent-26B-A4B-Preview

## 出来ること

- ServiceNowの公式モデルカードでは、企業システムやファイルを扱うツール利用エージェント・アシスタント向けと説明されている。単一・複数アプリのワークフロー、カスタマーサービス、技術サポート、スプレッドシート分析などを意図した用途として挙げている。入力はテキストと画像、出力はテキスト（ツール呼び出しを含む）。AutomationBench等の数値はモデル提供者の評価報告であり、利用者環境での性能保証ではない。

## 目的・背景

- Gemma 4 26B-A4B-itを後学習したServiceNow CoreAIのオープンウェイトモデル。公式カードは総パラメータ約26B、tokenごとの稼働パラメータ約4B、BF16重みと記載。投稿では64GB VRAM級の候補として紹介されているが、そのVRAM適合性は投稿者の暫定推算で、公式カードからは確認できない。

## 収録ファイル

- 公式モデルリポジトリのモデルカードにBF16重みと記載。ファイル一覧の個別構成はここでは確認していない。

## 実行条件

- 公式カードの記載は「最新バージョンのTransformersに対応」。具体的なVRAM要件、OS、依存関係の版、起動設定はカードに示されていない。投稿者の4K VRAM推算は実機確認済みの値ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードは最新バージョンのTransformersを利用するよう案内しているが、カード上で確認できた範囲に具体的なロードコードや実行手順はない。ツール権限をタスクに限定し、重大な操作には人の確認を求めるよう同カードは勧めている。

## 変更履歴

- 2026-12-23: 初回登録
