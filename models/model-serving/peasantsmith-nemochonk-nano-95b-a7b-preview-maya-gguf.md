---
name: "NemoChonk-Nano-95B-A7B-Preview-Maya-GGUF"
genre: "model-serving"
url: "https://huggingface.co/peasantsmith/NemoChonk-Nano-95B-A7B-Preview-Maya-GGUF"
model: "peasantsmith/NemoChonk-Nano-95B-A7B-Preview-Maya-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "量子化の忠実度は配布者の測定結果で、実タスクの成功率は不明。ライセンスの商用利用制限はモデルカードの説明に基づく。配布物には拒否応答に影響する任意の補助ファイルが含まれる。"
downloads: 144303
likes: 14
created: "2026-12-17"
updated: "2026-12-18"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2134475460256141357"]
fetched_at: "2026-12-21T11:07:23Z"
---

# NemoChonk-Nano-95B-A7B-Preview-Maya-GGUF

## 出来ること

- テキストと画像を入力してテキストを生成する GGUF 配布物。配布者によれば 95.2B パラメータの MoE で、6.7B がアクティブ。MTP を内蔵する。

## 目的・背景

- Mistral のモデルを Project Maya 向けに量子化し、メモリ容量に応じて選べるようにしたもの。配布者は保留テキスト80件、121Kトークンで元モデルとの次トークン分布の近さを評価している。

## 収録ファイル

- Maya-L は MXFP4、重み約60.0 GB、画像用ファイル込み約63.3 GB。Maya-M は IQ3_S、約45.9 GB、合計約49.3 GB。Maya-S は IQ2_M、約38.6 GB、合計約42.0 GB。共通の画像用 BF16 ファイルは約3.34 GB。各フォルダに SHA256SUMS がある。

## 実行条件

- 配布者の推奨メモリ合計は VRAM と RAM を合わせて L が約72～80 GB以上、M が約56～64 GB、S が約48～56 GB。Project Maya の Windows およびシェルでのセットアップ手順と llama.cpp の利用例が掲載されている。モデルカードでは Model-as-a-Service 事業、またはグループ売上が任意の12か月で10億米ドルを超える場合、別途商用ライセンスが必要と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Project Maya を導入し、Windows では START-MAYA.bat でモデルを選択する。シェルでは `./maya.sh --setup --model nemochonk-maya-l` を使用し、M または S を選ぶ場合は末尾を `nemochonk-maya-m` または `nemochonk-maya-s` に変更する。モデルカードによれば、セットアップ後にチャット画面と OpenAI・Anthropic 互換サーバーが起動する。

## 変更履歴

- 2026-12-22: 初回登録
