---
name: "Tressform"
genre: "3d-motion"
url: "https://github.com/Lynays/tressform"
repo: "Lynays/tressform"
license: "unknown"
flags: ["unverified"]
risk_notes: "README記載のモデル別品質比較、視覚的な効果、生成例は作者による報告で、独立した実測として確認していない。ライセンスは取得済み資料では確定できない。 GitHub APIでライセンスを確認できていません。"
stars: 51
forks: 2
open_issues: 0
size_kb: 10143
language: "Python"
created: "2026-12-19"
updated: "2026-12-22"
archived: false
commits_30d: 9
commits_90d: 9
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135254006746525739"]
fetched_at: "2026-12-22T09:01:09.169895+00:00"
---

# Tressform

## 出来ること

- READMEによると、Blender上でスタイライズされた連続薄面ヘアを、単一または複数視点の参考画像から分析・作成・継続編集・部分修整・読み取り専用レビューできる。開いた単層四角面の制御メッシュと未適用の細分化を保ち、輪郭に関わる細い毛束は別面、表面の細線や陰影はテクスチャで表す。写実的な毛髪グルーミングには向かない。

## 目的・背景

- READMEでは、参考画像に見える特徴を保ちつつ、見えていない側面・背面を補い、毛束の流れや重なりを確認できる編集可能な.blend工程を作るためのSkillと説明している。以下の効果やモデル別比較はREADME内の作者報告であり、独立検証済みの結果ではない。

## 依存関係

- READMEは第三者Pythonパッケージ不要としている。Blender内蔵Pythonのbpy、bmesh、mathutils、numpyと標準ライブラリを使う。

## 実行条件

- Blenderをローカルにインストールし、バックグラウンドのコマンドラインモードで実行する。Windows（PowerShell）、macOS（zsh）、Linux（Bash）に対応するとREADMEに記載。BlenderがPATHにない場合はBLENDER_BINで実行ファイルの絶対パスを指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、リポジトリをAgent Skillsディレクトリへ`tressform`という名前で配置し、`SKILL.md`と`references/`、`assets/`、`scripts/`、`agents/`を保持する。手動例は`git clone https://github.com/Lynays/tressform.git ~/.agents/skills/tressform`。Blenderの有無を`blender --version`で確認し、利用時はAgentに「用 $tressform 按参考图制作可编辑的 Blender 发型…」などの依頼を入力する。これはREADME記載の手順で、実環境での再現確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録
