---
name: "v-local-chat · 本地聊天分析面板"
genre: "other"
url: "https://github.com/YeJe-cpu/v-local-chat"
repo: "YeJe-cpu/v-local-chat"
license: "unknown"
stars: 146
language: "Python"
created: "2026-07-17"
updated: "2026-12-29"
forks: 59
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1501
archived: false
flags: ["unverified"]
risk_notes: "README記載の動作・機能・効果は独立確認していない。Windows対応は不明確で、READMEはmacOS限定としている。非商用 source-available とされるが、詳細条件はLICENSE本文の確認が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/leaf_sanren/status/2138270129632735388"]
fetched_at: "2027-01-01T02:59:54.127441+00:00"
---

# v-local-chat · 本地聊天分析面板

## 出来ること

- macOS上でWeChatのローカルチャット記録を整理し、群聊精華、素材抽出、対話バックアップを表示・エクスポートする。READMEは、画像・リンク・ファイル・動画を時間別にまとめる機能や、発言者・引用返信・@の構造化を説明している。作者は最新版での動作を報告しているが、独立検証ではない。

## 目的・背景

- 大量の群聊メッセージから有用な情報や素材を見つけやすくし、チャット記録を人や外部LLMが扱いやすい構造化テキストに整理することを目的としている。READMEによれば、本ツール自体はAI分析を行わない。

## 依存関係

- READMEの起動例では `flask`、`pycryptodome`、`zstandard` のインストールを案内している。READMEは、鍵の取得にfridaが必要と記載している。

## 実行条件

- README記載の対象はmacOS。鍵の準備、WeChatデータベースの復号、Flaskパネルの起動という手順を示している。鍵取得やデータ復号には本人が所有またはアクセス権を持つデータを使うようREADMEが求めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、(1) `docs/01-获取密钥-指引.md` に従って鍵を取得、(2) `python3 engine/decrypt_db.py --db-dir "<容器>/db_storage" --keys ~/.config/wechat-keys.json --out "~/Library/Application Support/wechat-local-vault/decrypted/current"` で復号、(3) `pip3 install flask pycryptodome zstandard` の後に `python3 panel/server.py` を実行する。

## 変更履歴

- 2027-01-01: 初回登録
