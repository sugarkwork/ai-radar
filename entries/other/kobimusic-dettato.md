---
name: "dettato"
genre: "other"
url: "https://github.com/kobimusic/dettato"
flags: ["unverified"]
risk_notes: "作者はベンチマーク結果を報告していますが、READMEにはパッケージが実行する4モデル全体の連鎖をまだ採点していないとあります。実際の音源での実用性は未確認です。楽器トラックへの振り分けは弱点として挙げられ、ジャズではサックス音符の4分の1がピアノトラックに入る例が作者から報告されています。"
repo: "kobimusic/dettato"
stars: 512
forks: 39
open_issues: 1
size_kb: 4154
language: "Python"
created: "2026-11-16"
updated: "2026-11-28"
archived: false
license: "Apache-2.0"
commits_30d: 4
commits_90d: 16
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/DidoofficialM/status/2135243455852904743"]
fetched_at: "2026-12-22T09:00:19.096870+00:00"
---

# dettato

## 出来ること

- 録音音声からMIDIを書き出し、楽器ごとのトラックとドラムトラックを作成するツール。READMEでは、CLIがMIDIとトラック・音符数・チューニング推定などを含むJSONを出力すると説明されています。

## 目的・背景

- 録音を音声ステムに分けるのではなく、DAWで編集できるMIDIに変換する用途です。作者は、音符のトラック振り分けが弱い段階として挙げ、ジャズではサックス音符の一部がピアノトラックに入ることがあると説明しています。ベンチマーク値は作者による報告で、README記載の採点は4モデル全体の連鎖を対象にしていません。

## 依存関係

- READMEに記載された依存関係の詳細は確認できません。

## 実行条件

- READMEのバッジにはPython 3.10以上とあります。GPUがあればCUDA、次にApple SiliconのMPSを使い、`--device cpu`でCPUを指定できると説明されています。モデル重みは初回利用時にHugging Face Hubからダウンロードされます。READMEのRequirements節は提示資料内で途中までのため、追加条件は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`pip install dettato` の後、`dettato song.mp3 -o out/` を実行すると、`out/song.mid` と `out/song.json` を出力します。複数のファイルやフォルダーを指定する例は `dettato song.mp3 other.wav folder/ -o out/` です。Pythonでは `import dettato`、`result = dettato.transcribe("song.mp3")`、`result.save_midi("song.mid")` の順で利用します。実行や出力は確認していません。

## 変更履歴

- 2026-12-22: 初回登録
