---
name: "HarmoChrono"
genre: "other"
url: "https://github.com/vovanphuc/HarmoChrono"
repo: "vovanphuc/HarmoChrono"
license: "unknown"
stars: 778
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-20"
forks: 136
open_issues: 0
commits_30d: 29
commit_cadence: "daily"
commits_90d: 29
size_kb: 55375
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとソースコード・ランタイム・連携部分はApache 2.0、事前学習済み重みはCC BY-NC-SA 4.0。重みには非商用条件がある。README記載の性能値は記載されたテスト条件に基づくもので、独立実測ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134421815418352049"]
fetched_at: "2026-12-21T16:17:23.764406+00:00"
---

# HarmoChrono

## 出来ること

- READMEでは、音声強調、音楽からのボーカル分離、会話中の特定話者の保持・除去を案内している。StudioにはVoice Clean、Music Splitter、Voice Lockがあり、Chrome拡張またはブラウザデモで利用できると説明。Python SDKは9つのプリセットをローカル実行し、PyTorchを使わないと記載されている。

## 目的・背景

- 音声通話の背景ノイズ低減や文字起こし向けの音声分離、カラオケ向けのボーカル・伴奏分離、重なった会話からの話者選択を目的とするツールとしてREADMEで紹介されている。

## 依存関係

- Python SDKはPyTorchなしで実行できるとREADMEに記載。README記載の最短手順ではPythonとpipを使用する。その他の依存関係はここでは特定しない。

## 実行条件

- READMEではPython 3.10以上を掲示。ブラウザ版とソースから展開した拡張はWebGPUまたはWebAssemblyでローカル実行し、モデル重みをオンデマンドで取得すると説明されている。対象ハードウェアでの実行性能はREADME記載のベンチマーク条件を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のPython CLI例:
```bash
python -m pip install --upgrade "harmochrono>=1.2.0"
harmochrono clean noisy.wav clean.wav --model se_base_48k
harmochrono separate song.wav --output-dir stems/
harmochrono lock meeting.wav speaker.wav --reference voice.wav --mode keep
```
`harmochrono models`でプリセット一覧を表示でき、`harmochrono bench --model sep_base_48k --device cpu`でデバイスを計測できると記載されている。これはREADME上の手順であり、実用・再現性は独立確認していない。

## 変更履歴

- 2026-12-22: 初回登録
