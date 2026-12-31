---
name: "Qwen3.8-FN-Venus-125BA6B-uncensored"
genre: "model-serving"
url: "https://huggingface.co/rSalone/Qwen3.8-FN-Venus-125BA6B-uncensored"
model: "rSalone/Qwen3.8-FN-Venus-125BA6B-uncensored"
license: "other"
downloads: 0
likes: 1
created: "2026-12-30"
updated: "2026-12-31"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/rS_alonewolf/status/2138575895845839179"]
fetched_at: "2026-12-31T11:47:44.221617+00:00"
---

# Qwen3.8-FN-Venus-125BA6B-uncensored

## 出来ること

- Qwen3.8-Flash-Nextを基にエージェント作業向けに追加学習されたAgent-Venus-125BA6Bの重みから拒否方向を除き、GGUFへ量子化したモデル。カードにはGGUF本体83.4 GBとStrata向けMTPファイル0.8 GBが記載されている。作者の評価ではAutomationBench 120件中60件を完了。これはカード記載の一回ずつの比較結果で、独立評価ではない。

## 目的・背景

- 作者は、Agent-Venusの拒否方向除去と量子化を行い、Qwen3.8-Flash-NextのGSQ-RCO IQ3_Sビルドを土台として重みを置き換えたと説明している。追加学習はこのモデル作成工程では行っていない。

## 収録ファイル

- モデルカード記載の収録物は83.4 GBのGGUFモデルと、公式Agent-Venus-125BA6B重みから変換したStrata向けMTP（0.8 GB）。ライセンスはQwen Community License 1.0。利用条件の詳細は同ライセンスを確認すること。

## 実行条件

- 作者はRTX 5090 1枚、RAM 128 GB、Strataで実行したと記載。速度185 tok/sはMTPありで、英語・日本語・コードの短いプロンプト12件を各1,000トークン生成し、各4回測定した平均。別環境での速度・動作は未確認。

対応言語: Hugging FaceのモデルページはEnglish、Chinese、Japaneseのタグを表示。作者の速度測定用プロンプトには英語・日本語・コードを使用。タグや評価プロンプトだけから、各言語での機能品質全般は判断できない。（出典: https://huggingface.co/rSalone/Qwen3.8-FN-Venus-125BA6B-uncensored）
日本語対応: 日本語プロンプト40件の評価を掲載。ただし本モデルの得点は57.5%で、Flash-Nextの67.5%を下回る。カードはこの差をサンプル数上、偶然の範囲としている。日本語対応の一般的な品質を保証する結果ではない。（出典: https://huggingface.co/rSalone/Qwen3.8-FN-Venus-125BA6B-uncensored）

## 使い方

- カードの手順はStrata 0.2.29でテキスト入力を試したもの。`hf download rSalone/Qwen3.8-FN-Venus-125BA6B-uncensored --local-dir venus`で取得し、Strata Terminalフォルダーから`./python/bin/python3 tools/iq_pack.py --gguf venus/Qwen3.8-FN-Venus-125BA6B-uncensored.gguf --out venus/pack`を実行してpackを作成する。カード掲載の`venus.json`に各ファイルの絶対パスを設定して`./bin/strata serve --config venus.json`で起動し、OpenAI互換APIを`http://127.0.0.1:8080/v1`で利用する。

## 変更履歴

- 2026-12-31: 初回登録
