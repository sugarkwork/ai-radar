---
name: "Confucius4-R2T2"
genre: "model-serving"
url: "https://github.com/netease-youdao/Confucius4-R2T2"
repo: "netease-youdao/Confucius4-R2T2"
license: "unknown"
stars: 924
language: "Python"
created: "2026-09-08"
updated: "2026-11-16"
forks: 91
open_issues: 4
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 6
size_kb: 52335
archived: false
flags: ["unverified"]
risk_notes: "READMEは中国語・英語以外の10言語の評価セットにもストリーミング改善が及ぶと述べていますが、この資料には言語名がありません。日本語への対応は確認できません。認識率と遅延はプロジェクト報告値で、独立実測ではありません。報告された発話遅延にはサービングとネットワーク時間が含まれません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2120488222471987353"]
fetched_at: "2026-12-02T22:22:14.619620+00:00"
---

# Confucius4-R2T2

## 出来ること

- Qwen3-ASR-1.7Bを基にしたストリーミング音声認識モデルです。READMEによると、チャンク長を80 ms〜2 sに設定でき、確定したテキストを後から書き換えずに出力します。オフライン転写とストリーミング転写に対応し、トピックや語彙のヒントを利用できます。

## 目的・背景

- リアルタイム字幕、同時音声翻訳、下流のNLP処理やLLMエージェントなど、認識結果を逐次利用する用途を想定しています。READMEによると、中国語と英語の音声1,500時間を用いたLongest Stable Prefix学習を行い、SFTとGRPOの2段階で言語デコーダーを更新しています。事前学習済みの音声エンコーダーとプロジェクターは固定されています。

## 依存関係

- READMEにはCondaまたはuvによる導入方法とDockerの利用方法が記載されています。推論バックエンドはvLLM、Hugging Face transformers、任意のllama.cppです。

## 実行条件

- モデルチェックポイントを取得し、選択した推論バックエンドを構成して実行します。READMEはオフライン推論とストリーミング推論の手順を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick StartまたはPython APIの例に従い、チェックポイントと推論バックエンドを用意して音声転写を実行します。ストリーミングではチャンク長と暫定トークン数を設定できます。導入方法としてConda、uv、Dockerが案内されています。

## 変更履歴

- 2026-12-04: 初回登録
