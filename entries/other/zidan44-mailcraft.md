---
name: "MailCraft"
genre: "other"
url: "https://github.com/ZIDAN44/mailcraft"
repo: "ZIDAN44/mailcraft"
license: "Apache-2.0"
stars: 334
language: "Rust"
created: "2026-10-14"
updated: "2026-12-22"
forks: 64
open_issues: 258
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 29759
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEはライセンスをMIT OR Apache-2.0のデュアルライセンスと記載する一方、GitHub APIのlicense値はApache-2.0のみ。API値だけではREADMEにあるMITの選択肢が表れない。 投稿の「MIT / Apache-2.0 双许可」とREADMEは一致しますが、GitHub APIのlicense値はApache-2.0です。APIの単一値だけではMIT側の扱いを確定できないため、ライセンス表記はREADMEに基づきます。対応する自然言語の一覧はREADME本文で確認できず、日本語対応は不明です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135016875692327245"]
fetched_at: "2026-12-22T07:26:06.670317+00:00"
---

# MailCraft

## 出来ること

- 公式READMEによると、MailCraftはIMAPまたはPOPとSMTP、JMAP、Exchange Online（Graph）、オンプレミスExchange（EWS）に対応するメールクライアントです。メールをローカルに保持し、オフライン検索、`.pst`/`.ost`の読み込みと`.pst`へのエクスポート、CalDAV/CardDAV、S/MIMEとOpenPGPの署名・暗号化、CLIや`--cmd`による操作を提供すると説明されています。対応OSはWindows、macOS、Linux、ブラウザー（JMAPアカウントのみ）です。READMEのインストール欄にはFreeBSD向けtarballも記載されています。

## 目的・背景

- READMEは、Microsoft Outlookの日常的なメール操作を自分のメールサーバーで行う、Rust製のローカル優先クライアントと説明しています。ローカルにメールのコピーを保持し、オフラインでも使えるとしています。

## 依存関係

- READMEのビルド説明ではRustのCargoワークスペースを使います。SCOWL辞書を含む英語スペル機能には、指定コミットの`storytold/craft-i18n`を任意のビルド入力として用意し、`CRAFT_I18N_DIR`を設定します。これがない場合もビルドでき、英語は内蔵の小規模な単語リストを使うと記載されています。

## 実行条件

- README記載の開発実行例は`cargo run --release -p mailcraft -- --sample`です。CLIの例は`cargo run -p mailcraft-cli -- commands`。メールアカウントを使う場合、CLIは`MAILCRAFT_PASSWORD`からパスワードを読み取るか、入力を求めると説明されています。ブラウザー版はJMAPアカウントのみ対応です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの開発実行例に従い、リポジトリで`cargo run --release -p mailcraft -- --sample`を実行するとサンプルメールボックスで起動します。サンプルを使わずアカウントを追加する場合は`--sample`を外します。配布版を使う場合は、README記載のOS別インストーラーまたはリリースページから入手します。

## 変更履歴

- 2026-12-22: 初回登録
