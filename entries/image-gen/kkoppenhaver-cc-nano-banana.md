---
name: "cc-nano-banana"
genre: "image-gen"
url: "https://github.com/kkoppenhaver/cc-nano-banana"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はこのリポジトリを「free」と紹介しているが、READMEは既定モデルの費用を約$0.04/画像と記載。投稿の無料という説明とREADMEの記載が食い違う。 投稿は「無料」と紹介していますが、READMEには既定モデルが約$0.04/画像と記載されています。利用料金や現在のモデル条件はREADMEだけでは確定できません。README記載の機能・効果は作者の説明で、実機での再現性は未確認です。"
repo: "kkoppenhaver/cc-nano-banana"
stars: 393
forks: 54
open_issues: 5
size_kb: 11
language: "unknown"
created: "2026-01-04"
updated: "2026-05-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/flxrnc/status/2131124404356546573"]
fetched_at: "2026-12-28T02:10:27.670240+00:00"
---

# cc-nano-banana

## 出来ること

- READMEは、Gemini CLIのnanobanana拡張を通じたテキストからの画像生成、既存画像の編集、写真修復、アイコン・図・パターン・連続画像の生成を機能として挙げています。これらはREADME上の説明で、個別の出力品質や再現性は未確認です。

## 目的・背景

- Claude Codeから画像生成・編集を使うためのskillとして案内されています。

## 依存関係

- README記載の前提条件はGemini CLI、Gemini APIキー、Gemini CLI用nanobanana拡張です。

## 実行条件

- READMEではAPIキーを環境変数 `NANOBANANA_GEMINI_API_KEY` に設定し、skillの `SKILL.md` を `~/.claude/skills/nano-banana/` に置く手順を案内しています。既定モデルは `gemini-2.5-flash-image`、高品質向けとして `gemini-3-pro-image-preview` を設定する例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install -g @google/gemini-cli` でGemini CLIを導入。
2. `NANOBANANA_GEMINI_API_KEY` にAPIキーを設定。
3. `gemini extensions install https://github.com/gemini-cli-extensions/nanobanana` で拡張を導入。
4. リポジトリの `SKILL.md` を `~/.claude/skills/nano-banana/` にコピーするか、README記載のgit clone手順で配置。

## 変更履歴

- 2026-12-28: 初回登録
