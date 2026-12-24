---
name: "π⁴ (Pi4)"
genre: "3d-motion"
url: "https://github.com/yyfz/Pi4"
repo: "yyfz/Pi4"
stars: 638
forks: 26
open_issues: 3
size_kb: 23642
language: "Python"
created: "2026-11-12"
updated: "2026-12-23"
archived: false
license: "unknown"
commits_30d: 4
commits_90d: 6
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Machinedelusion/status/2123100672405217396"]
fetched_at: "2026-12-24T08:45:02.921910+00:00"
---

# π⁴ (Pi4)

## 出来ること

- 単一画像、順不同の画像集合、カメラ校正情報のない動画を入力し、共有3Dシーン表現、カメラ姿勢、点トラックなどを推定するモデルとしてREADMEで紹介されている。READMEによると、モデルは約0.5Bパラメータで、形状と動きを1回のforward passで処理する。これらはREADME上の説明であり、独立した実測結果ではない。

## 目的・背景

- 幾何再構成と動き推定を単一モデルにまとめ、画像から動きのあるシーンを再構成することを目的とする。READMEには、論文の16種類の幾何評価設定での比較結果や、多数画像の処理についての著者側の説明がある。

## 依存関係

- README記載のQuickstartではLinux x86-64、Python 3.11、BF16対応NVIDIA GPU、CUDA 12.6対応ドライバーを使用する。requirements-cu126.txtでPyTorch 2.12.1 + CUDA 12.6、Triton 3.7.1、FlexGEMM backendなどを導入し、Tritonの実行時コンパイルにはGCCなどのCコンパイラが必要。CUDA runtimeはPyTorch依存パッケージから供給され、別途CUDA Toolkitは不要と説明されている。

## 実行条件

- READMEのQuickstartは、リポジトリ直下で環境を作成して依存関係を導入し、python example.pyに動画、出力先、query-frame、strideなどを指定して実行する手順。例ではFigure Skating動画の先頭150フレームを512×288で処理し、出力をviewer/serve.pyでブラウザー表示する。モデル重みはyyfz233/Pi4から自動取得・キャッシュされると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、condaでPython 3.11環境を作成し、requirements-cu126.txtをインストールする。次に `python example.py examples/figure_skating.mp4 --output outputs/quickstart --query-frame 0 --stride 1 --max-frames 150 --viewer` を実行する。結果は `python viewer/serve.py outputs/quickstart --port 8080` で表示できる。

## 変更履歴

- 2026-12-24: 初回登録
