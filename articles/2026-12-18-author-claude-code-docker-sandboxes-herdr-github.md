---
name: "Claude CodeをDocker Sandboxesとherdrで動かし、GitHub認証情報を代理注入する手順"
genre: "coding-agent"
url: "https://qiita.com/GawinGowin/items/58bc8f6a0a29d92d547d"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "通信拒否92件、gh auth tokenがプレースホルダーを返しgh api userが通ったこと、5時間半の接続維持は著者の報告で、独立した実測ではありません。環境ごとの再現性は未確認です。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136003811906883871"]
fetched_at: "2026-12-24T19:29:42.445208+00:00"
---

# Claude CodeをDocker Sandboxesとherdrで動かし、GitHub認証情報を代理注入する手順

## テーマ

- Docker SandboxesのmicroVM内でClaude Codeを動かし、ホスト側に置いたGitHub認証情報をsbxプロキシ経由で使う構成と、herdrおよびClaude Code Remote Controlの設定手順。

## 著者の主張

- 著者は、fine-grained PATを対象リポジトリに限定し、`sbx secret set github --command 'gh auth token'` で取得元コマンドを登録する構成を紹介しています。記事では、sandbox内の`gh auth token`が`gho_sbxproxy`で始まる代替値を返し、GitHub API要求ではプロキシが認証情報を注入したと報告しています。また、`sbx policy init balanced`による通信設定、`HERDR_AGENT=claude`を付けた起動、Remote Controlの有効化手順を記載しています。

## 裏取り・注意点

- Qiita本文に具体的なコマンド、設定、トラブル時の注意があり、記事を手順の一次出典として採用。Docker公式の`sbx secret set`資料は`--command`でホスト側のコマンドをsecret sourceとして登録し、必要時に値を解決する機能を説明しています。記事中の92件の拒否ログ、認証動作、5時間半の接続維持は著者の環境での報告であり、独立実測としては確認していません。Linuxでの利用条件として記事はUbuntu 24.04以降とKVMを挙げています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Qiita記事（公開日2026-12-18）: https://qiita.com/GawinGowin/items/58bc8f6a0a29d92d547d
Docker公式 `sbx secret set`: https://docs.docker.com/reference/cli/sbx/secret/set/

## 変更履歴

- 2026-12-24: 初回登録
