---
name: "Robin"
genre: "agent-framework"
url: "https://github.com/apurvsinghgautam/robin"
repo: "apurvsinghgautam/robin"
license: "MIT"
stars: 8314
language: "Python"
created: "2025-04-08"
updated: "2026-10-03"
forks: 1556
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 31175
archived: false
flags: ["unverified"]
risk_notes: "READMEの記述を根拠に登録。実際の環境での動作、調査の精度・実用性・再現性は確認していません。Docker起動後に開くUIのアドレスは、提供されたREADME本文では確認できません。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/ruyi3699/status/2121184043391672507"]
fetched_at: "2026-12-10T17:20:27.557797+00:00"
---

# Robin

## 出来ること

- 公式READMEは、LLMで検索クエリを改善し、ダークウェブ検索エンジンの検索結果を絞り込み、調査概要を作成するツールと説明しています。StreamlitのWeb UI、MCP経由の利用、調査内容に基づく追加質問、提案された検索語での追加調査も記載されています。これらはREADMEの説明であり、調査精度や効果を独立に確認したものではありません。

## 目的・背景

- READMEでは、教育および合法的な調査目的のツールとされています。利用者の地域や機関の規則に従うこと、第三者のLLM APIへ機微な検索語を送る場合は提供元の規約を確認することを求めています。

## 依存関係

- 検索にはTorが必要です。Linux/WSLでは `apt install tor`、macOSでは `brew install tor` の手順が示されています。LLM利用には対応プロバイダーのAPIキーまたはOllama等が必要です。DockerでOllamaを使う場合は、コンテナから到達できるようOllamaの待受設定と `--add-host=host.docker.internal:host-gateway` が必要と説明されています。

## 実行条件

- READMEはDockerによる起動を推奨し、ポート8501の公開と `.env` のマウントを含む起動例を掲載しています。APIキーは `.env` または環境変数で設定します。保存した調査をDocker再起動後も使う場合は `/app/investigations` に名前付きボリュームまたはローカルディレクトリをマウントします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のDocker手順: 1) `docker pull apurvsg/robin:latest` を実行。2) 作業フォルダーに `.env` を作成し、必要なプロバイダーのAPIキーを設定。3) `docker run --rm -v "$(pwd)/.env:/app/.env" --add-host=host.docker.internal:host-gateway -p 8501:8501 apurvsg/robin:latest` を実行。READMEにはブラウザーで開くアドレスも案内されていますが、提供された本文ではその値を確認できません。手順の実行と再現性は未確認です。

## 変更履歴

- 2026-12-10: 初回登録
