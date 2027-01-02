---
name: "Kroki"
genre: "other"
url: "https://github.com/yuzutech/kroki"
repo: "yuzutech/kroki"
license: "MIT"
stars: 4455
language: "JavaScript"
created: "2019-01-10"
updated: "2026-12-26"
forks: 345
open_issues: 130
commits_30d: 60
commit_cadence: "daily"
commits_90d: 100
size_kb: 106262
archived: false
flags: ["unverified"]
risk_notes: "投稿にある認証なしの処理実行、CVE番号、深刻度、修正版の詳細は添付READMEで確認できていない。脆弱性情報としての裏付けは未確認。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138571877903978842"]
fetched_at: "2027-01-02T08:16:30.923602+00:00"
---

# Kroki

## 出来ること

- テキスト記述から図を生成し、HTTP APIで画像を返す。READMEにはBlockDiag系、BPMN、C4、D2、Excalidraw、GraphViz、Mermaid、PlantUML、Structurizr、Vega、WaveDromなどの対応が記載されている。

## 目的・背景

- 複数の図生成ライブラリを統一HTTP APIから利用できるようにする。

## 依存関係

- READMEによると、Mermaid、BPMN、Excalidraw、diagrams.net（experimental）はゲートウェイとは別のコンパニオンコンテナで実行する。

## 実行条件

- ローカル実行例はDockerイメージを使う方法。コンパニオン機能を使う例ではDocker Composeを使用する。Podman、Kubernetes、手動インストールの案内もREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 図の種類と出力形式をURLに指定してPOSTし、図の記述をプレーンテキストで送る例がREADMEにある。例：`curl https://kroki.io/plantuml/svg --data-raw 'Bob -> Alice : hello'`。ローカル配置例は `docker run -d -p 8000:8000 yuzutech/kroki`。

## 変更履歴

- 2027-01-02: 初回登録
