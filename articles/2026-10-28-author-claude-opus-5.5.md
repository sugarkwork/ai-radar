---
name: "Claude Opus 5.5公式プロンプトガイドの要点"
genre: "article"
url: "https://x.com/tetumemo/status/2115386852098318727"
published: "2026-10-28"
flags: []
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/tetumemo/status/2120135667170852999"]
fetched_at: "2026-11-28T21:38:13.260138+00:00"
---

# Claude Opus 5.5公式プロンプトガイドの要点

## テーマ

- Claude Opus 5.5の公式プロンプトガイドから、従来モデル向けのプロンプトやエージェント運用を見直す際の要点を紹介する投稿。

## 著者の主張

- 投稿者は、effortはまずmediumから試す、思考を無効にした旧設定を見直す、長い作業ではチェックリストと進捗報告を使う、複数アプリを扱う前に関連情報を探索させる、貼り付けた文章をタグで囲む、複雑な図には画像処理ツールを使う、といったコツを挙げている。また「よく考えて」のような指示や抽象的なデザイン指定を見直すよう勧めている。

## 裏取り・注意点

- Anthropicの公式ガイドは、Opus 5.5ではthinkingが常時有効でeffortが思考量の主な調整手段となるため、まずmediumを起点に自分の評価で複数レベルを試すよう説明している。また、長時間の無人実行では未完了項目を追跡し、必要に応じて続行すること、チャット用system promptの思考指示を見直すこと、貼り付け文を区切って扱うことなどを案内している。mediumとOpus 5 highの比較はAnthropic自身の評価結果であり、独立した実測ではない。

対応言語: この投稿は日本語。取り上げたガイドはプロンプト設計・API設定を説明する資料で、利用者向け自然言語の対応言語一覧は確認できない。（出典: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5）
日本語対応: 不明。確認した公式ガイド本文には、日本語での入力・出力対応を明示する記述を確認できなかった。（出典: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5）

## 出典

- [Anthropic: Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) — effortの調整、長時間エージェント、チャットの思考指示、貼り付け文章の扱いなどの公式ガイダンス。

## 変更履歴

- 2026-12-04: 初回登録
