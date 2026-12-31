---
name: "3uFPSync"
genre: "other"
url: "https://github.com/khanhduytran0/3uFPSync"
repo: "khanhduytran0/3uFPSync"
license: "MIT"
stars: 2281
language: "Python"
created: "2026-12-19"
updated: "2026-12-19"
forks: 381
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 3401
archived: false
flags: ["unverified"]
risk_notes: "READMEにはFairPlay認証情報と再パーソナライズ済みIPAの説明があります。認証情報の利用権、対象アプリの権利、第三者端末での利用可否は確認できていません。記載されたテスト端末での導入・起動は作者の報告で、独立検証ではありません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Chenfacai0/status/2138503414976004391"]
fetched_at: "2026-12-31T22:00:26.232013+00:00"
---

# 3uFPSync

## 出来ること

- READMEによると、3uToolsのデバイス登録／AirFair同期サービスを利用し、再パーソナライズしたIPAをiOS端末へ転送する同期フローを実行します。任意の端末UDIDを指定でき、省略時は最初にUSB接続された端末を使うと説明されています。作者はテスト端末でインストールと起動に成功したと記載しています。

## 目的・背景

- READMEでは、削除済みアプリの永続署名を目的に、`afsync.rq`を逆解析する代わりに3uToolsの登録／AirFair同期サービスを再利用すると説明しています。対象アプリや認証情報の利用権・第三者端末での利用条件はREADMEから確認できません。

## 依存関係

- READMEは`requirements.txt`からPython依存パッケージをインストールする手順を示していますが、依存パッケージの一覧は確認できる資料に含まれていません。

## 実行条件

- Python 3.10以降が必要で、Python 3.13でテスト済みとREADMEに記載されています。USB接続端末を使うか、ネットワーク端末を対象にする場合はUDIDを指定して実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 仮想環境を作成して有効化し、`python -m pip install -r requirements.txt`を実行した後、`python run.py [UDID]`を実行します。UDIDを省略すると最初のUSB接続端末が対象になります。

## 変更履歴

- 2026-12-31: 初回登録
