---
name: "WhiteBox Live2D"
genre: "image-gen"
url: "https://github.com/whiteboxlab/whitebox-live2d"
flags: ["unverified"]
risk_notes: "Google Flowのゼロクレジット利用やAI Studioの費用目安は作者の記述。現在のサービス利用条件・料金は未確認。60fpsや表情保持率などの性能値は独立実測を確認できていない。"
repo: "whiteboxlab/whitebox-live2d"
stars: 10
forks: 0
open_issues: 0
size_kb: 18824
language: "Python"
created: "2026-12-14"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135299323411705884"]
fetched_at: "2026-12-22T13:26:17.309315+00:00"
---

# WhiteBox Live2D

## 出来ること

- 作者によると、キャラクター画像から透明レイヤーを作成・整列し、分層PSDを生成する。READMEではCubism 5の.moc3出力にPSD2Liveを利用する構成を紹介している。付属デモにはMediaPipeによる顔追跡、マイク連動の口形、OBS向け背景切替、WebGL2によるマスコット表示が記載されている。

## 目的・背景

- キャラクターの遮蔽部分の補画、レイヤー分割、PSD作成、リグ関連処理をAgent Skillの手順にまとめ、OBSやWebサイト向けの素材制作を支援する。

## 依存関係

- 画像生成はGoogle AI Studio API Key、Google FlowとPond・google-flow-skill、既存のブラウザー自動化ツール、手動プロンプト入力の4経路。テストコマンドにはuv、Pillow、NumPy、opencv-python-headlessが指定されている。Cubism 5出力について作者は外部のPSD2Liveを案内している。

## 実行条件

- Agentの技能ディレクトリまたはリポジトリ内で利用する。デモはPythonの静的HTTPサーバーで起動でき、READMEではビルドとnpm installは不要としている。第三者のキャラクター画像には原作者の許諾が必要と明記されている。対応OSの明示はREADMEにない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/whiteboxlab/whitebox-live2d.git` で取得する。
2. Agentの技能ディレクトリへ配置するか、リポジトリ内でCodex等を起動する。
3. キャラクター画像を渡し、whitebox-live2dを使ってLive2D素材を作成するよう依頼し、画像生成経路を選ぶ。
4. デモを見る場合はリポジトリ直下で `python -m http.server 8188 --directory demo` を実行する。

## 変更履歴

- 2026-12-22: 初回登録
