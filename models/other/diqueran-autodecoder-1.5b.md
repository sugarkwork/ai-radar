---
name: "autodecoder-1.5b"
genre: "other"
url: "https://huggingface.co/diqueran/autodecoder-1.5b"
model: "diqueran/autodecoder-1.5b"
license: "apache-2.0"
downloads: 885
likes: 2
created: "2026-12-09"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "解決率とUbuntu VMでの結果はモデルカード作者による報告で、独立した再現確認は未実施。Q4_K_M版は評価対象外。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131077987088929246"]
fetched_at: "2026-12-27T23:46:49Z"
---

# autodecoder-1.5b

## 出来ること

- Wazuh 4.xが標準ではデコードしないkey=value形式（syslogヘッダー付き・なし）のログ向けに、デコーダーXMLを生成するファインチューニングモデル。モデルカード記載のautodecoderツールは生成結果をwazuh-logtestで検査し、問題があれば最大3回修正する。自由文形式はツール側で非対応として扱う。

## 目的・背景

- 未知形式のログをWazuhで解析するためのデコーダー作成を支援する。モデルカードでは、生成結果を本番導入前に検証し、誤ったデコーダーを検出する設計として説明されている。

## 収録ファイル

- モデルカードには、評価に使われたGGUF Q8_0版（約1.6 GB）、未評価のGGUF Q4_K_M版（約1.0 GB）、PEFT LoRAアダプター、出力を制約するdecoder.gbnfが記載されている。ライセンスはApache-2.0。

## 実行条件

- モデルカードはQ8_0版についてllama.cppでCPU実行可能と記載。直接利用例ではllama-server、コンテキスト長4096、ポート8080、temperature 0とdecoder.gbnfを使う。autodecoderコマンド利用例にはGit、make、uv、Wazuh環境が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、autodecoderリポジトリを取得してmake installとmake labを行い、`uv run autodecoder propose my.log --model autodecoder-1.5b-Q8_0.gguf`を実行する。モデルを直接使う場合はllama.cppサーバーを起動し、学習時のsystem/userメッセージ、temperature 0、decoder.gbnfを指定してOpenAI互換APIへリクエストする。生成デコーダーは導入前にwazuh-logtestで確認するよう案内されている。

## 変更履歴

- 2026-12-27: 初回登録
