---
name: "VoxLock"
genre: "agent-framework"
url: "https://github.com/arbazsiddiqui/voxlock"
repo: "arbazsiddiqui/voxlock"
license: "Apache-2.0"
language: "Python"
created: "2026-10-11"
updated: "2026-11-17"
archived: false
flags: ["unverified"]
risk_notes: "Krispベンチマーク等の数値はリポジトリ作者による報告で、独立した再測定は確認していない。README記載の結果として扱う。"
stars: 212
forks: 19
open_issues: 3
size_kb: 4759
commits_30d: 0
commits_90d: 41
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Yuxing39/status/2136011229055549494"]
fetched_at: "2026-12-24T20:07:59.544772+00:00"
---

# VoxLock

## 出来ること

- 通話音声から通話相手の声を分離し、音声認識に渡す前に室内の他の人の声を抑える音声分離モデル。READMEには、CPUでのストリーミング、Pipecat・LiveKit連携、C++のsherpa-onnx利用、ファイル処理の手順が掲載されている。

## 目的・背景

- 音声エージェントや電話で、入力された通話音声から話者を自動で選び、他の声を音声認識に入る前に除去する用途として説明されている。README掲載のKrisp Voice Isolation Benchmarkでは265件の実録音を使用し、Parakeet TDT 0.6B v2で文字起こし、公開された評価方法で採点したと作者が説明している。

## 依存関係

- READMEの標準利用例は `pip install voxlock`。モデルは初回利用時にダウンロードされ、事前取得には `voxlock download` を使う。Pipecat連携は `pip install "voxlock[pipecat]"`、LiveKit連携は `pip install "voxlock[livekit]"` または `pip install livekit-plugins-voxlock` と記載。

## 実行条件

- READMEによると、ストリーミング入力は16 kHz float32の音声チャンクで、任意サイズのチャンクに対応。`live()` は話者の音声を3秒聞くまで入力をそのまま通し、その後に分離する。PipecatとLiveKitではそれぞれテストした連携パッケージ版が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `pip install voxlock` の後、`voxlock call.wav -o caller.wav` を実行する。Pythonでは `import voxlock`、`vl = voxlock.VoxLock()`、`call = voxlock.load_audio("call.wav")`、`caller = vl.isolate(call)` の順で処理する。

## 変更履歴

- 2026-12-24: 初回登録
