---
name: "Hojo-TTS-Light"
genre: "tts-audio"
url: "https://github.com/HojoAI/Hojo-TTS-Light"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はV2のストリーミング実行手順を案内しているが、READMEではストリーミング対応が未完了のロードマップ項目にある。 投稿はストリーミング実行手順を案内しているが、READMEではストリーミング対応は未完了。具体的な実行コマンドと日本語対応は不明。"
repo: "HojoAI/Hojo-TTS-Light"
stars: 582
forks: 9
open_issues: 9
size_kb: 1951
language: "Python"
created: "2026-05-08"
updated: "2026-11-05"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133519099221196846"]
fetched_at: "2026-12-25T05:24:04.568504+00:00"
---

# Hojo-TTS-Light

## 出来ること

- 中国語・英語の音声合成。40M版は中国語2種、英語13種の内蔵音声を提供。80M版は数秒の音声を使った声のクローニングに対応すると作者は説明している。ピンインによる発音修正も記載されている。

## 目的・背景

- Token-LM方式の軽量TTS。作者はSeed-TTS評価データセットで平均DNSMOSが4.0を超えると報告している。ストリーミング合成と感情・スタイル制御はロードマップ上の未完了項目。

## 依存関係

- ONNX形式のモデルと推論エンジンが提供されるとREADMEに記載されている。具体的なパッケージのバージョンは不明。

## 実行条件

- 作者はGPU不要のCPU合成を案内している。CPU要件、メモリ容量、対応OSはREADMEに記載されていない。READMEのライセンス表記はApache 2.0。

対応言語: 音声合成は中国語と英語に対応。（出典: https://github.com/HojoAI/Hojo-TTS-Light）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEではONNXモデルと推論エンジンの利用を案内している。40M版は内蔵音声、80M版のクローニングには参照音声を使用する。具体的な起動コマンドや引数は記載されていない。

## 変更履歴

- 2026-12-25: 初回登録
