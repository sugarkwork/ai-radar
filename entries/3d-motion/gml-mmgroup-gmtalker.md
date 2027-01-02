---
name: "GMTalker"
genre: "3d-motion"
url: "https://github.com/GML-MMGroup/GMTalker"
repo: "GML-MMGroup/GMTalker"
license: "unknown"
stars: 1259
language: "Python"
created: "2025-07-18"
updated: "2026-01-08"
forks: 64
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 114326
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEのclone手順は feima09/GMTalker を指定しており、対象として確認済みの GML-MMGroup/GMTalker と一致しない。添付資料から両者の関係を確認できないため、clone手順の適用先は不確定。 README内のclone先は対象URLと異なる feima09/GMTalker を指しており、対象リポジトリとの関係は添付資料から確認できない。ライセンスはGitHub APIで不明。READMEの「2GB VRAM」「ミリ秒応答」「クロスプラットフォーム」等の性能・対応範囲は独立検証されていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2139210071343333582"]
fetched_at: "2027-01-02T08:19:31.847279+00:00"
---

# GMTalker

## 出来ること

- READMEでは、Unreal Engine描画の対話型デジタルヒューマンとして、音声認識、音声合成、自然言語理解、リップシンク駆動を統合すると説明している。LLM、カスタムAgent、ローカル知識ベースとの接続、ウェイクワード、割り込み、アバターのカスタマイズにも触れている。これらはREADME記載の機能説明で、独立した動作確認ではない。

## 目的・背景

- プレゼンテーション、拡張、商用統合に使える3Dカートゥーン型デジタルヒューマンのデモを提供するプロジェクトとREADMEは説明している。

## 依存関係

- READMEのクイックスタートではFunASRとMeloTTSを使う構成を案内し、バックエンドのDocker起動例も掲載している。ソースからの完全な依存関係は添付READMEだけでは確認できない。

## 実行条件

- README記載の要件はWindows 10以降またはLinux、RAM 8GB以上、NVIDIA CUDA対応GPU推奨、最低2GB VRAM。WindowsとLinuxの起動例、およびAndroidを含む対応の主張もある。これらの対応・性能はREADMEの記述であり、独立検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、リポジトリをcloneし、Windowsでwebui.bat、Linuxでwebui.shを起動する。Docker利用時はdocker-compose up -dまたはREADME掲載のdocker run例を使う。起動後に設定Web UIを利用し、別途配布されるUE実行ファイルを起動する流れ。なお、clone例のURLは対象リポジトリと異なるため、対象リポジトリで同じ手順が使えるかは確認できない。

## 変更履歴

- 2027-01-02: 初回登録
