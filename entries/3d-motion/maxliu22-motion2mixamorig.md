---
name: "Motion2MixamoRig"
genre: "3d-motion"
url: "https://github.com/MaxLiu22/Motion2MixamoRig"
repo: "MaxLiu22/Motion2MixamoRig"
license: "Apache-2.0"
stars: 2244
language: "Python"
created: "2026-08-29"
updated: "2026-10-24"
forks: 300
open_issues: 9
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 48
size_kb: 38947
archived: false
flags: ["unverified"]
risk_notes: "実験段階（README記載）。READMEではmacOS（Apple Silicon）でのテストを記載していますが、他環境での実用性・再現性は未確認です。入力は全身が映る1人の動画または写真が必要で、SMPL-XモデルとMixamoキャラクターを別途用意します。初回実行時に約5 GBの推論ウェイトを取得し、指検出では追加で約2.7 GBのHaMeRウェイトが必要です。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/0xKense1/status/2129585502839812117"]
fetched_at: "2026-12-07T09:41:41.133282+00:00"
---

# Motion2MixamoRig

## 出来ること

- 公式READMEによると、動画の人物動作または静止画のポーズを、Adobe Mixamoでリグ付けされた3Dキャラクターへ移す実験的なツールです。プレビュー動画と、BlenderやUnityに読み込めるスキン付きGLBを出力すると説明されています。記事の機能説明はREADME記載に基づき、独立した実機検証ではありません。

## 目的・背景

- ゲーム開発向けに、1人の人物の動作をMixamoキャラクターへ転送するCLIパイプラインとBlender 4.2以降の拡張を提供します。READMEは動画入力について、人物が1人で頭から足先まで常に画面内に見えることを要件としています。

## 依存関係

- README記載のCLI手順はPython 3.11以降と、依存パッケージおよびプロジェクトのインストールを必要とします。ffmpegは推奨で、ない場合もパイプラインは動作するものの、出力動画は無音となりブラウザーで再生できないと説明されています。初回の実行時にGVHMRウェイト約5 GBを取得し、`--detect-hands`使用時はHaMeRウェイト約2.7 GBも取得します。

## 実行条件

- 動画実行にはSMPL-Xモデル、MixamoキャラクターFBX、1人が全身映った動画が必要です。静止画実行では動画の代わりに全身が写った1人の写真を使用できます。指検出を使う場合はMANO右手モデルも必要です。Blender拡張はBlender 4.2以降と外部Python環境を使います。READMEが報告するテスト環境はmacOS（Apple Silicon）です。

対応言語: READMEは英語、簡体字中国語、繁体字中国語、韓国語、日本語、ドイツ語、ロシア語、アラビア語、ベトナム語、フィリピン語、タイ語、フランス語、メキシコスペイン語、トルコ語、ネパール語、インドネシア語、ポーランド語、オランダ語、イタリア語、ブラジルポルトガル語、ウクライナ語、チェコ語、ヒンディー語、スウェーデン語のREADME翻訳を掲載。音声・文章等の機能別対応言語については記載なし。（出典: https://github.com/MaxLiu22/Motion2MixamoRig）
日本語対応: READMEの日本語訳が存在する。入力・出力の自然言語対応については記載がなく、このツールの機能における日本語対応は不明。（出典: https://github.com/MaxLiu22/Motion2MixamoRig）

## 最短手順

- CLIではREADMEの手順に従い、リポジトリをcloneしてPython 3.11以降の仮想環境を作成し、`pip install --upgrade pip setuptools wheel`、`pip install "numpy>=1.26"`、`pip install --no-build-isolation "chumpy==0.70"`、`pip install -e .`の順で導入します。素材を指定の`assets/`配下に用意し、`m2mr doctor`で確認後、`m2mr run`を実行します。BlenderではリリースZIPをPreferences → Get Extensions → Install from Diskから導入し、3D ViewportのNパネルでMotion2MixamoRigを選び、Install Runtime、モデルとキャラクターの指定、動画選択、Generate Motionの順に操作します。

## 変更履歴

- 2026-12-07: 初回登録
