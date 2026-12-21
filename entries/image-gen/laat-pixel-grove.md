---
name: "Pixel Grove"
genre: "image-gen"
url: "https://github.com/laat/pixel-grove"
repo: "laat/pixel-grove"
license: "CC0-1.0"
stars: 6
language: "Python"
created: "2026-12-16"
updated: "2026-12-16"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 10563
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/dextune/status/2134574533353074893"]
fetched_at: "2026-12-21T03:56:50.525230+00:00"
---

# Pixel Grove

## 出来ること

- READMEによると、ブラウザー上でSeed・Growth・Decayを調整してピクセルアートの木を生成し、プレビュー背景と地面の影を含まない160×160の透過PNGを保存できます。Blenderシーンを開き、Growth・Decay・Seedを設定してF12でレンダリングする方法も案内されています。

## 目的・背景

- READMEは、ゲームで使える木のスプライトを生成し、生成器や作品を再利用できるものとして説明しています。作者は、葉のクラスターが小枝と一緒に動き、Seedが葉の形を保つと説明しています。ブラウザーとBlenderでは描画方式が異なり、陰影や個々のエッジ画素に差が出る場合があるとも記載されています。

## 依存関係

- ブラウザーデモはREADME上ではサーバー不要のモダンブラウザーで実行できます。ソース再生成にはBlender 4.0.2でテストしたと記載されています。GIFとスプライトシートの再生成にはImageMagickのconvert・montageコマンドが必要です。

## 実行条件

- ブラウザー利用はデモを開くか、リポジトリ一式を隣接させた状態でdocs/index.htmlをローカルで開きます。BlenderではGrove.blendを開いてScene Properties → Custom PropertiesからGrowthとDecayを0〜1で設定し、Seedを選んでF12を押します。ソース生成コマンドはリポジトリルートで実行します。READMEによれば、この処理はシーンを消去し生成ファイルを上書きします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、ブラウザーデモを開き、Seed・Growth・Decayを調整してDownload PNGを選びます。Seedと両スライダーの値を保存すると同じ木を再現できるとREADMEに記載されています。Blenderで再生成する場合は、リポジトリルートから `blender --background --factory-startup --python-exit-code 1 --python tree.py` を実行します。

## 変更履歴

- 2026-12-21: 初回登録
