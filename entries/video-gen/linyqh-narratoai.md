---
name: "NarratoAI"
genre: "video-gen"
url: "https://github.com/linyqh/NarratoAI"
flags: ["unverified"]
risk_notes: "外部APIの利用料金・上限は添付READMEでは確定できない。音声エンジンの対応条件は版やOSによって異なる。"
repo: "linyqh/NarratoAI"
stars: 12227
forks: 1653
open_issues: 14
size_kb: 10858
language: "Python"
created: "2024-08-12"
updated: "2026-10-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2133504228270178638"]
fetched_at: "2026-12-25T07:18:13.780167+00:00"
---

# NarratoAI

## 出来ること

- READMEによると、LLMを利用した解説文作成、動画の自動編集、音声ナレーションと字幕生成をまとめて扱う。短編ドラマの編集、剪映の下書き出力、複数のTTSエンジンにも対応するとされる。

## 目的・背景

- 映像解説の制作工程をまとめるツール。READMEではMoneyPrinterとMoneyPrinterTurboを参考に再構成し、映像解説機能を追加したと説明している。

## 依存関係

- ローカル実行手順はuv、Python、Streamlit、設定ファイルのAPIキーを使用する。Docker Composeによる起動方法も記載されている。

## 実行条件

- READMEの要件はWindows 10/11またはmacOS 11以上、Python 3.12以上。CPU 4コア以上、メモリ8GB以上を推奨し、GPUは必須ではないとしている。macOS向け統合パッケージはApple Silicon arm64、Windows向けはx64。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README推奨の統合パッケージをOSに合わせて展開する。Windowsではupdate-windows.batの完了後にstart.batを起動する。ソースから実行する場合はリポジトリを取得し、uv syncを実行、config.example.tomlをconfig.tomlにコピーしてAPIキーを設定し、uv run streamlit run webui.py --server.maxUploadSize=2048で起動する。

## 変更履歴

- 2026-12-25: 初回登録
