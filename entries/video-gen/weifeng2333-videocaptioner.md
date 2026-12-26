---
name: "VideoCaptioner"
genre: "video-gen"
url: "https://github.com/WEIFENG2333/VideoCaptioner"
repo: "WEIFENG2333/VideoCaptioner"
license: "GPL-3.0"
stars: 16874
language: "Python"
created: "2024-10-31"
updated: "2026-09-12"
forks: 1469
open_issues: 225
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 65745
archived: false
flags: ["unverified"]
risk_notes: "READMEは「识别准确率高」「效率高」などの効果を述べていますが、独立した検証結果は確認していません。LLM中継サービスの料金・利用条件はREADMEの記載だけでは確認できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124137001859313979"]
fetched_at: "2026-12-26T14:08:23.734305+00:00"
---

# VideoCaptioner

## 出来ること

- 公式READMEによると、音声認識、字幕の最適化・翻訳、字幕に基づく配音、字幕の動画への合成、動画のダウンロードをCLIから実行でき、GUIデスクトップ版も提供されています。README記載の認識エンジンにはfaster-whisper、whisper-api、bijian、jianying、whisper-cppがあり、翻訳サービスにはLLM、Bing、Googleがあります。

## 目的・背景

- READMEは、音声認識から字幕の区切り・最適化、翻訳、動画合成までを一連の処理として案内しています。

## 依存関係

- READMEにはpipでCLIとGUIをインストールする手順があります。LLMによる字幕最適化や翻訳を使う場合はAPI Key等の設定が必要とされています。無料機能として案内された必剪の音声認識とBing翻訳は、API設定不要と記載されています。

## 実行条件

- README記載の基本導入は `pip install videocaptioner` です。Windows向けインストーラーとmacOS向けスクリプトも案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`videocaptioner transcribe video.mp4 --asr bijian` で音声を字幕化し、`videocaptioner subtitle input.srt --translator bing --target-language en` で字幕を翻訳します。全工程の例は `videocaptioner process video.mp4 --target-language ja` です。LLM機能を使う場合は `videocaptioner config set` でAPI Key、API Base、モデルを設定します。

## 変更履歴

- 2026-12-26: 初回登録
