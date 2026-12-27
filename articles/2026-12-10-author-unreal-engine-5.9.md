---
name: "Unreal Engine 5.9: エージェント連携と制作機能"
genre: "coding-agent"
url: "https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "投稿ではWeb向けパッケージについてLauncherビルドにも触れているが、確認した公式記事は現時点でソースビルドとC++プロジェクトが必要と説明している。必要条件は公式記事の記載に合わせて扱う。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131599930489778552"]
fetched_at: "2026-12-27T13:19:38.355086+00:00"
---

# Unreal Engine 5.9: エージェント連携と制作機能

## テーマ

- Unreal Engine 5.9のエージェント連携、Python自動化、生成機能、アニメーション、Gaussian Splats、Web向け出力などの新機能をEpicが紹介する公式リリース記事。

## 著者の主張

- Epicによると、Unreal AssistantからClaude Code、Codex、Cursor、OpenCodeをエディター内で利用でき、Unreal MCP経由でエディターのツールやシーン情報を扱える。MCPのツールセットはレベル構築、描画、性能プロファイリング、ゲームプレイのデバッグ・テストなどを含み、MaterialやBlueprintの編集箇所にはノードへ移動するリンクが付くという。拡張されたPython APIでも反復可能な作業を自動化できるとしている。Unreal Canvasではテキスト、参照画像、既存シーンから画像・3Dメッシュ・動画を生成し、生成物をプロジェクトへ取り込めると説明。Guided Animationではテキスト、スプライン、キーフレームのポーズ指定からSequencer上のアニメーションを生成し、手作業で調整できるとしている。

## 裏取り・注意点

- 上記の機能説明と操作の概要はEpic公式記事の記載に基づく。独立した実機検証や性能測定は行っていない。記事は複数機能を紹介するリリース記事であり、各機能の詳細な設定手順や再現条件までは示していない。Epicは一部機能をExperimentalとし、本番利用向けと見なすべきでない場合があると注意している。Web出力について、公式記事はWebAssembly/WebGPUとモバイルレンダラーを使い、現時点ではソースビルドとC++プロジェクトが必要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Epic Games公式記事「Unreal Engine 5.9 is now available」

## 変更履歴

- 2026-12-27: 初回登録
