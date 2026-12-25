---
name: "f*ck_data_brokers"
genre: "other"
url: "https://github.com/gary23w/f-ck_data_brokers"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は750社以上のデータブローカーを収録すると主張する一方、READMEは一覧について「All 600 and more」と記載し、別箇所では「More than 700」としており、件数が一致しない。 README内の対象ブローカー数は「All 600 and more」と「More than 700」で揺れており、投稿の「750家以上」と一致する件数は確認できません。提示されたREADME範囲ではMCP対応の記載を確認できません。削除依頼を送れることと、相手が実際にデータを削除することは別であり、削除完了は保証されません。"
repo: "gary23w/f-ck_data_brokers"
stars: 11816
forks: 866
open_issues: 7
size_kb: 4467
language: "Python"
created: "2026-11-26"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2133297864340385895"]
fetched_at: "2026-12-25T17:41:51.903888+00:00"
---

# f*ck_data_brokers

## 出来ること

- 作者のREADMEによると、登録済みデータブローカーの一覧取得、居住地の法域に応じた削除・オプトアウト依頼文の作成、メール送信または送信用ページの生成、返信への対応案作成、返信のない相手へのフォロー、拒否時の苦情申立先案内を行う。依頼の送信やツールの案内は、実際の削除完了を示すものではない。

## 目的・背景

- 作者は、データブローカーから個人データを削除する作業を支援する目的で公開したと説明している。作者の体験やブローカー数などの記述は作者による説明であり、独立した確認ではない。

## 依存関係

- READMEでは、単一のPythonファイルで、依存パッケージは不要と説明されている。メール送信時はメールプロバイダーの設定が必要で、READMEはGmail、Yahoo、iCloudのサーバー設定や、他プロバイダーのサーバー入力に言及している。

## 実行条件

- README記載の要件はPython 3.8以降とメールアドレス。AIやアカウントは不要と説明されている。メール送信機能では、プロバイダーによってアプリパスワードや送信サーバー設定が必要になる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: ZIPをダウンロードして展開し、展開先のターミナルで `python fuck_data_brokers.py` を実行する。メニューで氏名・メールアドレス・法域などを設定し、ブローカー一覧を取得して依頼文を作成する。送信は生成された `outbox/send.html` からメールアプリを開く方法、または `python fuck_data_brokers.py send` を使う方法が案内されている。

## 変更履歴

- 2026-12-25: 初回登録
