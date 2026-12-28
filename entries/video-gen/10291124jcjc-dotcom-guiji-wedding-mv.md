---
name: "guiji-wedding-mv"
genre: "video-gen"
url: "https://github.com/10291124jcjc-dotcom/guiji-wedding-mv"
repo: "10291124jcjc-dotcom/guiji-wedding-mv"
license: "unknown"
stars: 598
language: "unknown"
created: "2026-12-07"
updated: "2026-12-07"
forks: 96
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 27435
archived: false
flags: ["unverified"]
risk_notes: "READMEでは利用にImageGenとMAGI-2の各チャネルが必要とされるが、利用条件・料金・アカウント要件は不明。リポジトリのライセンスも不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130867607985066054"]
fetched_at: "2026-12-28T05:49:01.581257+00:00"
---

# guiji-wedding-mv

## 出来ること

- 2枚の写真とストーリーから、婚礼MV用の脚本と生成プロンプトを作る手順を提供する。READMEでは、各セグメントに開始・終了時刻、カメラ位置、動作の起点と終点、切り替え方を記述し、ImageGenで人物と空景の参照画像を作成、MAGI-2で分割した動作を指定して動画を生成する流れを案内している。生成後は人物、切点、主要動作を確認してから配楽する。

## 目的・背景

- 新郎新婦の写真と二人の思い出を入力に、脚本・参照画像のリスト・動画生成プロンプトを組み立て、婚礼MV制作に使うことを目的とする。README掲載の海辺の作例については、作者がMAGI-2で一度生成した30.16秒・16:9の動画と説明している。

## 依存関係

- READMEによると、参照画像制作にはImageGen、動画生成にはMAGI-2の各チャネルが必要。各チャネルの契約・料金や追加依存関係はREADMEに記載がない。

## 実行条件

- リポジトリの内容をCodexユーザーSkillディレクトリに配置し、Codexで`$guiji-wedding-mv`を呼び出す。README記載の既定パスは`~/.codex/skills/guiji-wedding-mv`、Windowsでは`%USERPROFILE%\.codex\skills\guiji-wedding-mv`。画像・動画の制作には対応するImageGenおよびMAGI-2チャネルが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. SkillをCodexユーザーSkillディレクトリへ配置する。2. `$guiji-wedding-mv`を呼び出し、2枚の写真とストーリーを渡して脚本とプロンプトを作る。3. 必要な参照画像をImageGenで用意し、脚本の分割動作をMAGI-2で生成する。4. 人物、切点、主要動作を確認してから配楽する。READMEは詳細な脚本・プロンプト例を`references/script-and-prompts.md`、作例の切点と動作時間を`references/coastal-example.md`に案内している。

## 変更履歴

- 2026-12-28: 初回登録
