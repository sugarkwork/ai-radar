---
name: "Qwen4-35B-A3B-QNN（Omko 2-bit Snapdragon NPU版）"
genre: "model-serving"
url: "https://huggingface.co/omko-ai/Qwen4-35B-A3B-QNN"
model: "omko-ai/Qwen4-35B-A3B-QNN"
license: "other"
downloads: 688
likes: 4
created: "2026-12-07"
updated: "2026-12-21"
flags: ["unverified"]
risk_notes: "速度・初回トークン時間・オフライン動作は配布者または投稿者の主張で、独立検証は未確認。モデルカード記載の速度は30 tok/s、投稿は27–29 tok/sとしており、測定条件の差は不明。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/crazyMLguy/status/2135483282582331637"]
fetched_at: "2026-12-22T23:52:13Z"
---

# Qwen4-35B-A3B-QNN（Omko 2-bit Snapdragon NPU版）

## 出来ること

- モデルカードでは、Snapdragon 8 Elite Gen 5のHexagon NPU向けに2-bit化したQwen4-35B-A3B（35B MoE）と説明されている。入力はテキストのみ。Omkoの測定報告では生成速度30 tok/s、2,000-tokenプロンプト時の初回トークン8.36秒。

## 目的・背景

- 配布者は、Snapdragon 8 Elite Gen 5（SM8850）端末のNPUで動かすためのビルドとして公開している。モデルカードではピーク使用メモリ11.5 GB、コンテキスト長16,384 tokensと記載。速度や品質の値は配布者による測定・比較の報告であり、独立実測ではない。

## 収録ファイル

- モデルカードによると、モデル、端末用Omko runtime、pipパッケージ、ライセンスファイル、各ファイルのSHA-256を記載したconfig.jsonを収録。QAIRTは再配布できないため含まれない。モデルカード記載のモデルサイズは12.2 GB、初回ダウンロード量は24.11 GB。

## 実行条件

- AndroidのSnapdragon 8 Elite Gen 5（SM8850）端末、USBデバッグ、adbを使えるLinux・macOS・Windowsコンピューター、pipx、Hugging Face CLI、Qualcomm QAIRT 2.51.200が必要とされる。モデルカードはXiaomi 17 Ultraで速度を測定したと記載。Qualcommの利用条件によりQAIRTは別途入手が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの手順: 1) コンピューターにpipxとHugging Face CLIを用意し、QAIRT 2.51.200を別途入手する。2) `hf download omko-ai/Qwen4-35B-A3B-QNN omko-0.6.8-py3-none-any.whl --local-dir .`、続けて `pipx install ./omko-0.6.8-py3-none-any.whl` を実行する。Omko 0.5以降が既に導入済みならこの工程は省略可。3) `QAIRT_ROOT=<QAIRT 2.51.200のフォルダー> omko chat omko-ai/Qwen4-35B-A3B-QNN` でチャットを起動する。初回はモデルをダウンロードし端末へインストールする。モデルカードにはQAIRTの版が一致しない場合に停止する旨も記載されている。

## 変更履歴

- 2026-12-23: 初回登録
