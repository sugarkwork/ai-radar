---
name: "Muse-Glimmer-1.5-30B-Betelgeuse-GGUF"
genre: "model-serving"
url: "https://huggingface.co/Betelgeuse-AI/Muse-Glimmer-1.5-30B-Betelgeuse-GGUF"
model: "Betelgeuse-AI/Muse-Glimmer-1.5-30B-Betelgeuse-GGUF"
license: "apache-2.0"
downloads: 5985
likes: 16
created: "2026-12-21"
updated: "2026-12-21"
flags: ["unverified"]
risk_notes: "利用者が入力・出力に使える自然言語の対応範囲は、確認した配布ページと公式READMEで明示を確認できず不明。実行条件はREADME記載のLinux x86-64 / CUDA SM86向けで、Windowsの検証は未確認。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135349653109387715"]
fetched_at: "2026-12-22T19:15:05Z"
---

# Muse-Glimmer-1.5-30B-Betelgeuse-GGUF

## 出来ること

- Muse Glimmer 1.5 30BのINT4ターゲットGGUFと、DFlash-2およびSoloSpecのドラフターをBetelgeuse向けに配布。READMEではBetelgeuse v0.10.1を使った投機的デコード、通常デコード、ローカルOpenAI互換サーバーの起動例を掲載している。性能・長文脈の数値は配布者が記載した測定報告で、独立した再測定結果ではない。

## 目的・背景

- 配布READMEによると、元のINT4コード、FP16スケール、FP16オフセットを保つFQ4_G256形式で提供し、Betelgeuseの実行時に非埋め込み線形射影をMT12形式へロスレスにパックする構成。対象はBetelgeuseのpacked FQ4_G256 / MT12 / ZipVerify / BasinKV runtime向け。

## 収録ファイル

- README記載の内容: Muse-Glimmer-1.5-30B-FQ4-G256.gguf（14,381,453,504 bytes）、drafts/Muse-Glimmer-DFlash-mix.gguf（1,109,625,280 bytes）、drafts/Muse-Glimmer-DFlash-32223.gguf（1,190,615,488 bytes）、drafts/Muse-Glimmer-DFlash-43224.gguf（1,337,020,864 bytes）、drafts/Muse-Glimmer-SoloSpec-F16.gguf（235,297,504 bytes）、SHA256SUMS、LICENSE、USAGE_POLICY.md、NOTICE.SoloSpec。各GGUFのSHA256は配布READMEに掲載。

## 実行条件

- 配布者のREADMEが示す基準環境はRTX 3060 12 GiB（SM86）、Intel i5-12400、RAM 16 GiB、CUDA 13 runtime、NVIDIA driver 580+。同READMEは配布GGUFをBetelgeuse向けとし、FQ4_G256非対応の一般的なllama.cppビルドではターゲットを読み込めないと記載。Windows実行はv0.10.1で未検証と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ダウンロード例: `hf download Betelgeuse-AI/Muse-Glimmer-1.5-30B-Betelgeuse-GGUF --local-dir ~/Models/Muse-Glimmer-1.5-30B-Betelgeuse-GGUF`。README記載の推奨起動例は、ターゲットファイルを`M`、mixドラフターを`MIX`に設定したうえで `bel-server -m "$M" -c 262144 --parallel 1 --host 127.0.0.1 --port 18080 -a Muse-Glimmer-1.5-30B --temp 0 --glimmer-mode agent --glimmer-draft "$MIX"`。これは配布者による手順記載であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-22: 初回登録
