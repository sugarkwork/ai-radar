---
name: "MangaNinja"
genre: "image-gen"
url: "https://github.com/ali-vilab/MangaNinjia"
flags: ["unverified"]
risk_notes: "READMEのライセンスバッジはCC BY-NC 4.0を示していますが、GitHub API上のライセンス値はunknownです。適用されるライセンス条件は一次資料間で確認できていません。README記載の手順や効果は独立検証していません。 GitHub APIでライセンスを確認できていません。"
repo: "ali-vilab/MangaNinjia"
stars: 766
forks: 65
open_issues: 19
size_kb: 16744
language: "Python"
created: "2024-12-23"
updated: "2025-03-02"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/pirippi/status/2134327071568781459"]
fetched_at: "2026-12-20T08:24:40.004826+00:00"
---

# MangaNinja

## 出来ること

- 作者は、参照画像を線画に自動で位置合わせして着色する手法と、点による制御を説明しています。Gradioでは参照画像と対象画像を入力し、必要に応じて対応点を指定して生成します。これらはREADMEにある作者の機能説明で、独立した実機検証結果ではありません。

## 目的・背景

- 論文「MangaNinja: Line Art Colorization with Precise Reference Following」の公式実装として公開されています。READMEでは、アニメ業界の着色作業を加速することを期待すると述べています。

## 依存関係

- READMEはconda環境をenvironment.yamlから作成する手順を示し、Stable Diffusion、CLIP、ControlNet lineart、Annotators、およびMangaNinjaの重みを配置するよう案内しています。具体的なパッケージ構成や各重みの版は、提示されたREADME本文だけでは確定できません。

## 実行条件

- README記載の手順ではGitとcondaを使います。推論はscriptsディレクトリでbash infer.sh、Gradioはconfigs/inference.yamlで重みのパスを設定してからpython run_gradio.pyを実行します。Windows対応についてREADMEは別の配布リポジトリを案内し、6GB VRAMで自動インストールとモデルダウンロードが必要と記載しています。この案内先の仕様は本リポジトリの条件として確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの手順でリポジトリをcloneし、conda env create -f environment.yaml、conda activate MangaNinjaを実行します。2. READMEが挙げるモデル重みを取得し、指定されたcheckpoints構成に配置します。3. 推論はscriptsでbash infer.shを実行します。Gradioを使う場合はconfigs/inference.yamlで重みのパスを設定し、python run_gradio.pyを実行します。READMEではGradio上で参照画像と対象画像をアップロードし、Process Images、任意の対応点指定、Generateの順に操作すると説明しています。

## 変更履歴

- 2026-12-20: 初回登録
