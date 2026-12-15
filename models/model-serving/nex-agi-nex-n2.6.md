---
name: "Nex-N2.6"
genre: "model-serving"
url: "https://huggingface.co/nex-agi/Nex-N2.6"
model: "nex-agi/Nex-N2.6"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "性能値と内部評価はNex-AGIによる報告で、独立検証ではない。321B規模のモデルを実際に動かせるハードウェア構成や必要メモリは、このページの記載からは確定できない。"
downloads: 2129
likes: 105
created: "2026-11-10"
updated: "2026-11-11"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2120804617948672460"]
fetched_at: "2026-12-15T07:51:32.439426+00:00"
---

# Nex-N2.6

## 出来ること

- Nex-AGIは、Nex-N2.6をGLM-5.3-Flashを基にしたマルチモーダルなエージェント向けモデルと説明しており、コンピューター操作、コーディング、ツールを使う長いタスク向けとしている。ページ記載のOSWorldなどのスコアや内部評価は提供者の報告値であり、独立実測ではない。

## 目的・背景

- 公式ページによると、前版Nex-N2.5-Proから、推論の反復を減らし、現在の環境で利用可能なツールへの準拠を改善することを目指したリリース。反復率1.6%などの値はチーム内評価の報告。

## 収録ファイル

- 公式ページでは約321BパラメータのFP8量子化ウェイトを含むと説明している。モデルカードには重みのほか、config.json、generation_config.json、chat_template.jinjaなどが掲載されている。ライセンス表示はApache-2.0。

## 実行条件

- 公式ページはGLM-5.3-Flash対応の推論ランタイムを求め、セルフホストにはSGLangとハードウェアに適合するFP8構成を案内している。モデル規模に対して必要なGPU・メモリの具体的な最低要件はページから確認できない。記載された手順は未検証で、実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式ページの例では、SGLang公式デプロイガイドに従ってFP8対応構成でサーバーを起動し、配布ウェイトのパスとserved-model-nameを指定する。ポート8000でOpenAI互換サーバーが待ち受けた後、/v1/chat/completionsへcurlでリクエストを送る例がある。chat templateのreasoning_effortはlow、high、maxで、既定値はmaxと記載。これはページに記載された手順であり、実行確認はしていない。

## 変更履歴

- 2026-12-15: 初回登録
