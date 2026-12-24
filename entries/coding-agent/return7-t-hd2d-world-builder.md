---
name: "HD-2D 地图工坊（HD-2D World Builder）"
genre: "coding-agent"
url: "https://github.com/Return7-T/hd2d-world-builder"
repo: "Return7-T/hd2d-world-builder"
license: "MIT"
stars: 377
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-24"
forks: 47
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 3208
archived: false
flags: ["unverified"]
risk_notes: "README称浏览器白模和Godot场景已测试，完整场景在Godot桌面端通过；Unity与Unreal完整流程尚未验证。README列出的Godot条件为4.8 Forward+。实际环境中的复现性及独立效果未确认。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Maxdkhye/status/2136136756970111073"]
fetched_at: "2026-12-24T19:41:58.272223+00:00"
---

# HD-2D 地图工坊（HD-2D World Builder）

## 出来ること

- AIプログラミング助手向けのSkillで、自然言語の要望から屋外マップの複数ルート案を比較し、選んだ案を歩行可能な3D白模にできます。生成物はブラウザーで試走でき、GLBとGodotプロジェクトも出力します。地図データの検査、視点・遮蔽チェック、Blenderでの地面支持と頭上空間の確認用スクリプトも含みます。READMEはUnityとUnrealの完全な制作フローは未検証としています。

## 目的・背景

- 先にルートと空間構成を白模で試し、通行性を確認してから建物や素材を作り込むための制作支援です。READMEでは主に屋外エリアを対象とし、インストールパッケージには制作手順、段階別プロンプト、4組のサンプルデータ、生成器、検査スクリプト、テンプレートが含まれると説明しています。完成済みの町やキャラクター素材は含まれません。

## 依存関係

- READMEの手動生成手順ではNode.js 18以上が必要で、Three.jsコンポーネントはオフライン同梱です。GodotでのプレビューにはGodot 4.8 Forward+が記載されています。建模やプレイ確認には対応するソフトウェアをローカルに用意する必要があります。

## 実行条件

- SkillフォルダーをAI助手が読むプロジェクトSkill用ディレクトリに置き、対応機能がない場合はプロジェクト内のSKILL.mdを直接読ませます。手動生成はSkillフォルダーからNode.jsスクリプトを実行し、出力先を空にします。ブラウザー版は生成先のindex.htmlを開き、WASDで移動、Spaceで俯瞰表示に切り替えます。READMEはブラウザーとGodotで白模を試したとし、完全なシーンはGodotデスクトップで動作確認済みと述べています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHubの配布ZIPを展開するか、リポジトリのskills内からhd2d-world-builderフォルダーをコピーします。2. そのフォルダーをAI助手が読むSkillディレクトリに置きます。3. プロジェクトを開き、中国語などで作りたい場所とルートを記述して案を出させます。手動でサンプルを生成する場合は、フォルダー内で `node scripts/check-world.mjs examples/terraces/world.json`、続けて `node scripts/blockout.mjs examples/terraces/world.json ../demo-port` を実行し、生成先の `index.html` を開いて試走します。

## 変更履歴

- 2026-12-24: 初回登録
