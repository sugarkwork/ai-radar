---
name: "Watershed"
genre: "video-gen"
url: "https://github.com/Leonxlnx/watershed"
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、measuredでもlicenseはunknownです。利用・再配布条件は確認できません。 GitHub APIでライセンスを確認できていません。"
repo: "Leonxlnx/watershed"
stars: 317
forks: 43
open_issues: 1
size_kb: 3646
language: "Python"
created: "2026-12-12"
updated: "2026-12-12"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/yeemio/status/2138143388700664244"]
fetched_at: "2027-01-01T18:14:19.615594+00:00"
---

# Watershed

## 出来ること

- READMEによると、Python、ModernGL、GLSLで構成した3Dレンダラーを使い、地形・水面・植生・鳥などを含むシーンをカメラ移動とともにレンダリングし、映像を書き出せます。READMEには40秒・8ショットの作品例と、静止画プレビュー、個別ショット、全体レンダー、映像出力の手順があります。これらはREADMEの説明であり、独立した動作検証ではありません。

## 目的・背景

- READMEでは、コード内に作った4つの風景を撮影するような映像を制作する目的を説明しています。参照画像は構図と光の参考にし、各フレームはカメラがジオメトリの中を移動して得るとしています。

## 依存関係

- README記載の再構築要件はPython 3.13、compute shaderに対応するOpenGL 4.5ドライバー、libx264とzscaleを含むFFmpeg、ffprobeです。Pythonパッケージはrequirements.txtからインストールする手順です。

## 実行条件

- READMEの例はPowerShellで、展開したソースディレクトリから実行します。完全レンダーは数時間以上かかり、作業領域として数十GBを使うと記載されています。グラフィックスドライバーによって浮動小数点結果にわずかな差が出る場合があるとの説明もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 新しいビルド用の空ディレクトリを使い、READMEの例に従って仮想環境を作成し、requirements.txtをインストールします。その後、`build.py check`で確認し、`build.py stills --shots 0 1 4 7`で選択ショットの静止画を作成します。低解像度の映像確認には`build.py pilot`を使います。全体レンダーと出力にはREADME記載の`build.py all`、`build.py finish`を使います。

## 変更履歴

- 2027-01-01: 初回登録
