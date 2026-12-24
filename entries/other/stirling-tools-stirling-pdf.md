---
name: "Stirling PDF"
genre: "other"
url: "https://github.com/Stirling-Tools/Stirling-PDF"
repo: "Stirling-Tools/Stirling-PDF"
license: "unknown"
stars: 99666
language: "TypeScript"
created: "2023-01-27"
updated: "2026-12-24"
forks: 8890
open_issues: 519
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 779495
archived: false
flags: ["unverified"]
risk_notes: "READMEはライセンス詳細をLICENSEへ案内していますが、添付資料にLICENSE本文がないため、ライセンス条件と利用制限は未確認です。UIは40以上の言語に対応するとREADMEにありますが、言語一覧がないため日本語対応は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135789280836645272"]
fetched_at: "2026-12-24T06:05:49.731806+00:00"
---

# Stirling PDF

## 出来ること

- 公式READMEは、PDFの編集、結合、分割、署名、墨消し、変換、OCR、圧縮など50以上のツールを提供すると説明しています。UI上のノーコードパイプラインと、ほぼすべてのツールで利用できるREST APIも案内されています。README記載の機能説明であり、個別の動作は独立検証していません。

## 目的・背景

- READMEでは、文書を外部サービスへ送信せずにPDFを扱えるオープンソースの編集プラットフォームとして紹介されています。デスクトップアプリ、ブラウザーUI、自前サーバーへの導入方法が示されています。

## 依存関係

- READMEのクイックスタートはDockerを使います。その他の依存関係は添付READMEに記載がありません。

## 実行条件

- README記載の最短起動方法は `docker run -p 8080:8080 docker.stirlingpdf.com/stirlingtools/stirling-pdf` です。デスクトップ版やKubernetesを含む他の導入方法は公式ドキュメントを参照するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerを利用できる環境でREADME記載の `docker run -p 8080:8080 docker.stirlingpdf.com/stirlingtools/stirling-pdf` を実行し、READMEが示すローカルのポート8080へアクセスします。

## 変更履歴

- 2026-12-24: 初回登録
