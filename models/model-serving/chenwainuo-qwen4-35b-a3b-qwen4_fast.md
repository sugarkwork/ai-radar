---
name: "Qwen4-35B-A3B-qwen4_fast"
genre: "model-serving"
url: "https://huggingface.co/chenwainuo/Qwen4-35B-A3B-qwen4_fast"
model: "chenwainuo/Qwen4-35B-A3B-qwen4_fast"
license: "apache-2.0"
downloads: 46579
likes: 31
created: "2026-12-08"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "速度・精度・長文脈の数値は配布者が記載した測定結果で、独立には確認していない。環境やハードウェアによって結果が異なる可能性がある。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/aiaicreate/status/2131249920032272390"]
fetched_at: "2026-12-27T20:41:20Z"
---

# Qwen4-35B-A3B-qwen4_fast

## 出来ること

- Qwen4-35B-A3Bをローカル環境で動かすための事前パッケージ済み重みを配布。モデルカードにはCUDAおよびApple Silicon向けMetal 3.1の推論エンジン、ブラウザチャットUI、OpenAI互換APIの利用方法が掲載されている。

## 目的・背景

- 配布者は、GPUのVRAM容量や種類に合わせた量子化済みファイルをまとめ、手動の重みパッキングなしでローカル実行できる構成として説明している。

## 収録ファイル

- モデルカードによると、nvfp4/にはBlackwell向けのQwen重み、DFlash2、FP8 PLE shardが含まれ約45 GB。iq3_xxs/には複数のNVIDIA GPUおよびApple Silicon向けの量子化重み、PLE関連GGUF、DFlash2等が含まれ約27 GB。tokenizer-compat/にはトークナイザーとチャットテンプレートが含まれ約15 MB。

## 実行条件

- カード記載の目安は、32 GB以上のBlackwell GPUでnvfp4/（約45 GB）、12–48 GBのNVIDIA GPUでiq3_xxs/（約27 GB）、Apple Siliconでiq3_xxs/とMetal 3.1。カードにはLinux・Windowsの起動手順があり、Apple Siliconはdeploy.shによる自動検出と説明されている。実際の必要メモリや性能は機種・設定に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載のLinux手順は、公式エンジンリポジトリをcloneして`bash deploy.sh --serve`を実行する方法。Windows向けにはPowerShellのdeploy.ps1を使う手順が掲載されている。配布者によれば、起動後にローカルのブラウザUIとOpenAI互換APIを利用できる。

## 変更履歴

- 2026-12-27: 初回登録
