---
name: "ldraw-mecha"
genre: "agent-framework"
url: "https://github.com/anteloc/ldraw-mecha"
repo: "anteloc/ldraw-mecha"
license: "AGPL-3.0"
stars: 27
language: "Python"
created: "2026-10-03"
updated: "2026-11-07"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 72
size_kb: 65922
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2131056358032109959"]
fetched_at: "2026-12-28T00:04:05.520507+00:00"
---

# ldraw-mecha

## 出来ること

- READMEでは、LDrawの`.mpd`ソースから機構を推定し、部品間の相互作用を計画して、Blender用Pythonコードでリグを作成しアニメーションさせる仕組みと説明されています。作者掲載のサンプルには、クレーン、飛行機、ミニフィグのアニメーションがあります。

## 目的・背景

- 作者は、モデルの構築に関する注釈を付けた`.mpd`ファイルが、エージェントによるモデル構造や機構の理解に役立つという着想から開発したと説明しています。サンプルの生成結果や推論の評価はREADME中の作者の報告であり、独立した実測としては確認していません。

## 依存関係

- READMEのセットアップ表には、uv 0.9.3、bun 1.4.4、ldraw-annotator 0.5.0、ldraw-xray 0.5.0、jev-rerank 0.5.0、mpd2glb 0.9.1、Blender 5.2.3、LeoCAD 26.09、LDraw parts library（latest）が記載されています。jev-rerank用の`TYPESAFE_API_KEY`は任意の環境変数として例示されています。

## 実行条件

- Python 3.12以上が必要です。macOSではgit-lfsが必要と記載されています。Linux x86_64はWIP・未テストで、git-lfsとBlenderおよびLeoCADのグラフィックライブラリが必要です。WindowsもWIP・未テストで、WSL2（Ubuntu）内で実行する条件です。セットアップは依存ツールをリポジトリ内にローカル導入し、シェル設定ファイルへの環境変数追加が必要とREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneしてOSに合うセットアップスクリプトを実行することです: `git clone https://github.com/anteloc/ldraw-mecha.git`、`cd ldraw-mecha`、`./setup-macos.sh`（Linuxは`./setup-linux.sh`、Windowsは`./setup-win-wsl.sh`）。シェル設定に環境変数を追加した後、VS Codeまたは端末を再起動し、注釈済みモデルの選択には`python3 model-selector/serve.py`を実行します。詳細な使用例はREADMEが案内するHOWTO動画に掲載とされています。

## 変更履歴

- 2026-12-28: 初回登録
