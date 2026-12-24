---
name: "audiogen.cpp"
genre: "tts-audio"
url: "https://github.com/audiohacking/audiogen.cpp"
repo: "audiohacking/audiogen.cpp"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEは実験的プロジェクトと明記。README掲載の性能比較は測定環境や手順の詳細が示されておらず、独立した再現確認もないため、速度差は作者側の報告として扱う。 GitHub APIでライセンスを確認できていません。"
stars: 5
forks: 1
open_issues: 0
size_kb: 514
language: "Python"
created: "2026-06-23"
updated: "2026-06-24"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2136054291148456212"]
fetched_at: "2026-12-24T11:17:49.919438+00:00"
---

# audiogen.cpp

## 出来ること

- Dasheng-AudioGenのGGUF重みを使い、テキストから音声を生成するC++17/GGML推論エンジン。READMEでは、音声、音楽、効果音、環境音を生成できるモデルとして説明されている。caption、speech、asr、sfx、music、envの各プロンプトタグ、生成時間、拡散ステップ数、guidance scale、seed、CPUスレッド数を指定でき、プロンプトファイルによるバッチ処理にも対応すると記載されている。

## 目的・背景

- READMEは、Python実装に対するC++実装の速度比較を掲載し、Apple Metalで25ステップ・10秒生成の場合に約3.7倍と報告している。比較条件の詳細や独立した検証結果はREADMEに示されていない。

## 依存関係

- README記載の手順ではGitサブモジュールを初期化してビルドする。モデル取得には`make download-models`またはHugging Face CLIの`hf download`を使う手順がある。元の重みから変換する場合は`convert/requirements.txt`のPython依存関係をインストールする。

## 実行条件

- READMEはMetal（macOS）、CUDA（Linux）、CPU向けのビルドコマンドを記載している。F16モデルは約5.7GB、Q8は約3.8GB、Q4は約2.8GBと説明されている。実行にはモデルファイル一式が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/audiohacking/audiogen.cpp`で取得し、リポジトリ内で`git submodule update --init --recursive`を実行する。macOSでは`make metal`、CPUのみなら`make cpu`、Linux CUDAでは`make cuda`でビルドし、`make download-models`でモデルを取得する。READMEの例では、ビルドした`dasheng-audiogen`にモデルファイル4つ、`--caption`、`--output`を指定してWAVを生成する。

## 変更履歴

- 2026-12-24: 初回登録
