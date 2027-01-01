---
name: "The Nu Html Checker (vnu)"
genre: "other"
url: "https://github.com/validator/validator"
repo: "validator/validator"
license: "MIT"
stars: 2034
language: "Java"
created: "2010-12-03"
updated: "2027-01-01"
forks: 346
open_issues: 3
commits_30d: 49
commit_cadence: "daily"
commits_90d: 100
size_kb: 85506
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137754094597259755"]
fetched_at: "2027-01-01T18:01:42.209658+00:00"
---

# The Nu Html Checker (vnu)

## 出来ること

- HTML・CSS・SVGの意図しない誤りを検出できます。コマンドラインやスクリプトからの一括検査、自前のHTTP検査サービスとしての運用にも対応します。

## 目的・背景

- Web文書の検査を、コマンドライン、HTTP API、ブラウザーから利用できるNu Html Checkerです。READMEは、自前の検査サービスを運用する場合、26.12.22以降へ更新するよう注意を掲載しています。

## 依存関係

- `vnu.jar` と `vnu.war` はJava 17以上が必要です。Linux・Windows・macOS向けの事前コンパイル済みバイナリにはJavaランタイムが含まれ、別途Javaのインストールは不要とREADMEにあります。

## 実行条件

- コマンドライン利用例は `java -jar ~/vnu.jar [OPTIONS]... FILES|DIRECTORY|URL...`。自前のHTTPサービスとしては、OS別バイナリ、`vnu.jar`、またはサーブレットコンテナ向けの`vnu.war`が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、Dockerで `docker run -it --rm -p 8888:8888 ghcr.io/validator/validator:latest` を実行します。自前の検査サービスを公開する場合は、READMEの注意に従い26.12.22以降を使用してください。

## 変更履歴

- 2027-01-01: 初回登録
