---
name: "Code-driven H3"
genre: "video-gen"
url: "https://github.com/xxheyu/code-driven-h3"
repo: "xxheyu/code-driven-h3"
license: "Apache-2.0"
stars: 106
language: "Python"
created: "2026-12-26"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 3666
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Machinedelusion/status/2139045738344599752"]
fetched_at: "2027-01-01T19:50:13.520835+00:00"
---

# Code-driven H3

## 出来ること

- 公式READMEによると、MiniMax H3で動き・タイミング・カメラ経路を制御し、動画編集、長尺動画、複雑なアクションを生成できる。編集では入力動画と変更・保持領域を示す制御マップを使い、長尺動画ではBlenderで全体の動きを先にレンダリングしてから5秒単位で生成する。複雑なアクション例ではBlenderの3Dリグを使う。READMEは追加学習なしで制御できると説明している。

## 目的・背景

- 動画生成時の動き、タイミング、カメラ経路をプログラムで指定し、プロキシ動画やローカルのdenoising guidanceを通じてH3の生成を誘導する構成。READMEには、元動画の見た目を保ちながら対象の経路を指定する編集例、長尺動画のドリフト補正、接触や衝突回避を扱うアクション例が記載されている。効果の記述はリポジトリ作者による説明であり、独立した実測結果としては確認していない。

## 依存関係

- READMEのQuick StartではPython 3.10とnumpy、pillow、av、opencv-python-headless 4.11.0.86を使う。H3実行環境の例ではFFmpeg 6以上、PyTorch 2.7.0、torchvision 0.22.0、torchaudio 2.7.0、CUDA 12.8向けwheelおよびrequirements.txtを指定している。CodexまたはOpenAI APIを使う設定例もあり、プロンプトから編集プログラムを作る場合などにCodex CLIが必要とREADMEに記載されている。

## 実行条件

- H3の重みをダウンロードするか、既存の重みの場所をCVM_MODEL_ROOTに設定する。既定例はテキスト符号化にcuda:0、VAEと出力にcuda:1を使い、十分なメモリがある単一GPUでは両デバイスをcuda:0に指定できる。長尺動画・アクションの例はBlender 4.5をPATHに追加するかCVM_BLENDERに実行ファイルを設定する。オンラインのCodex/OpenAIサービスを使う場合、プロンプトやサンプルフレームが外部サービスに送信されるとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.10環境でREADME記載の依存パッケージを導入し、`python -m examples.preview_race`を実行すると5秒のプロキシ動画を確認できる。H3を使う場合は、READMEの手順で環境と重みを用意する。動画編集は入力クリップと編集プログラムを指定して`python -m inference.edit_video --source ... --program ... --output ...`を実行する。長尺動画と複雑なアクションには、それぞれ`python -m inference.generate_long`、`python -m inference.generate_action`の例がREADMEに掲載されている。

## 変更履歴

- 2027-01-01: 初回登録
