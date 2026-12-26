---
name: "Hy4-flash · Maya GGUF"
genre: "other"
url: "https://huggingface.co/peasantsmith/Hy4-Flash-Maya-GGUF"
model: "peasantsmith/Hy4-Flash-Maya-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "量子化品質の数値は配布者による測定報告で、独立検証ではない。配布者はTencent Hy Licenseでの配布と説明しており、同ライセンスの追加条件を確認して利用すること。"
downloads: 170438
likes: 62
created: "2026-11-18"
updated: "2026-12-09"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2123993309802631474"]
fetched_at: "2026-12-26T09:13:59Z"
---

# Hy4-flash · Maya GGUF

## 出来ること

- Tencent Hy4-flashをGGUF形式に量子化したモデル群。配布者の説明ではテキストと画像を入力でき、画像入力にはvision fileが必要。Project Maya向けのvision encoderやdrafterも掲載されている。量子化サイズはMaya-XS、S、M、L。llama.cppのHy4-flash対応ブランチでも利用する手順が案内されている。

## 目的・背景

- 配布者はProject Mayaでの利用を目的にした量子化版として公開。モデルカードによると、元モデルの会話形式を使ったキャリブレーション、各expertへの誤差フィードバック付き丸め、レイヤーごとの感度に応じたビット割り当てを行ったとしている。

## 収録ファイル

- 各サイズにモデルGGUF、共通のFP8 n-gram table（63.4 GB）、vision encoder（約0.8 GB）、Project Maya用drafterが掲載されている。モデルファイルはXS 44.8 GB、S 53.0 GB、M 68.4 GB、L 89.5 GB。MTP draft blockもBF16版（7.5 GB）と量子化版（1.69 GB）が掲載されている。

## 実行条件

- 配布者の目安ではRAMとVRAMの合計はXS 56–64 GB、S 68–80 GB、M 80–96 GB、L 104–128 GB。共通の63.4 GB n-gram tableはSSD/NVMe上に置く。Project MayaではXSは8 GB以上のGPU、S/M/Lは約12 GB以上のGPUを目安としている。NVIDIAはLinux/Windows、AMDはLinux対応と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Project Mayaは配布者の案内に従い、リポジトリを取得して `./setup.sh --setup --model hy4-flash-maya-xs` を実行する（Windowsは `START-MAYA.bat`）。llama.cppではHy4-flash対応の未マージPRブランチをビルドし、モデルとvision fileを指定して `llama-server` を起動する。両GGUF shardを同じフォルダに置く。配布ページにはllama.cpp、Ollama、vLLMなどの起動例も掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
