---
name: "smolcade_core — 決定論的シミュレーションコアのRust API文書"
genre: "article"
url: "https://docs.rs/smolcade-core/latest/smolcade_core/"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "unverified：文書に記載されたAPI仕様を確認したが、実機での動作や再現性は独立検証していない。投稿にある420試合の実行、複数ゲームでの利用、バランス調整効果はこの文書では確認できない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138236159423889411"]
fetched_at: "2026-12-31T08:24:19.108758+00:00"
---

# smolcade_core — 決定論的シミュレーションコアのRust API文書

## テーマ

- SmolcadeのRustクレート smolcade_core のAPI文書。決定論的なゲームシミュレーションコアを、無頭環境で扱うためのAPIを示す。

## 著者の主張

- 文書は、コアがファイルシステム・時計・OSへアクセスせず、呼び出し側がソースを文字列で渡してゲームを1 tickずつ進めると説明している。Game APIにはJSONとLuaソースからの生成、tick単位の入力、状態のJSON取得、ハッシュ取得、Lua gameplay testsの実行が記載されている。これらは文書上の仕様説明であり、独立した動作確認ではない。

## 裏取り・注意点

- docs.rsの smolcade-core 0.0.1 文書で確認。ゲーム定義の具体的な書式やCLI手順、投稿にある420試合の実行・4作品への適用は、このAPI文書からは確認できない。決定論性や無頭利用の実機再現性も独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式API文書: https://docs.rs/smolcade-core/latest/smolcade_core/

## 変更履歴

- 2026-12-31: 初回登録
