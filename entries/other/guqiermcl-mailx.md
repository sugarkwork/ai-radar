---
name: "MailX"
genre: "other"
url: "https://github.com/GuqierMcl/MailX"
repo: "GuqierMcl/MailX"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "READMEでは、macOS・Windows・Linuxのビルドについて「These builds have not been verified on every platform yet.」としています。どの環境で未確認かは特定されていません。"
stars: 895
forks: 79
open_issues: 44
size_kb: 24405
language: "Rust"
created: "2026-10-14"
updated: "2026-12-26"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2132823299319382204"]
fetched_at: "2026-12-26T08:55:15.376827+00:00"
---

# MailX

## 出来ること

- 公式READMEによると、Gmail、iCloud、Outlook、Microsoft 365、QQ Mail、163 Mailなどのメールボックスをまとめて管理でき、IMAP/SMTPサーバーは手動設定で追加できます。組み込みAIアシスタントは、複数アカウントをまたいだ返信が必要なメールの検索、返信文の下書き、受信箱の整理を支援すると説明されています。メール本文の翻訳機能もあり、DeepL・Microsoft・Googleのキーを使う場合も、翻訳内容を送信する前に利用者が同意するとしています。メール、下書き、添付ファイルはローカル保存と説明されています。

## 目的・背景

- READMEは、複数の受信箱をまとめるローカル中心のAIメールクライアントとしてMailXを紹介しています。これらは作者による機能・設計の説明で、独立した実機検証結果ではありません。

## 依存関係

- ソースからビルドする場合のREADME記載の前提条件は、package.jsonで指定された版のBun、rust-toolchain.tomlで指定されたRustツールチェーン、Tauriのプラットフォーム依存関係です。

## 実行条件

- READMEはWindows、macOS、Linux向けの配布ビルドを案内しています。Linuxのx64・ARM64パッケージは、Ubuntu 22.04、Debian 12、Deepin 23、openKylin 2.0以降、またはglibc 2.35以降が必要とされています。ビルドは全プラットフォームで検証済みではないとREADMEに記載されています。

対応言語: READMEが明記するアプリのインターフェース言語は英語と中国語です。AIによるメール作成・翻訳機能の対応言語は、この記載からは確認できません。（出典: https://github.com/GuqierMcl/MailX）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースビルドの前提条件を用意したうえで、README記載のコマンドを実行します。

```sh
bun install --frozen-lockfile
bun run desktop:dev
```

## 変更履歴

- 2026-12-26: 初回登録
