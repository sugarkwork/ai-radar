---
name: "Hindsight"
genre: "agent-framework"
url: "https://github.com/hindsightai/hindsight"
repo: "hindsightai/hindsight"
license: "MIT"
stars: 72560
language: "Python"
created: "2025-10-30"
updated: "2026-12-13"
forks: 9096
open_issues: 241
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 878839
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順と機能説明は公式リポジトリの記載に基づく。手元での実行・再現性は未確認。READMEは「RAGやナレッジグラフ等の代替手法の短所を解消し、長期メモリ課題で最先端の性能」と主張しているが、これはREADME上の説明であり、ここでは独立に検証していない。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/triggerkkk/status/2132256935097643413"]
fetched_at: "2026-12-14T00:27:51.664185+00:00"
---

# Hindsight

## 出来ること

- 公式READMEはHindsightを、エージェントが時間とともに学習するためのメモリシステムと説明している。READMEに記載された主な操作は、情報を保存するretain、記憶を検索するrecall、応答を生成するreflect。これらはREADME上の機能説明であり、実行結果は独立に確認していない。

## 目的・背景

- 公式READMEは、会話履歴の再生だけに焦点を当てるメモリシステムに対し、Hindsightは学習するエージェントを目指すと説明している。また、長期メモリのベンチマーク性能を主張しているが、ここではその性能を独立に検証していない。

## 依存関係

- Docker利用例ではLLM APIキーを環境変数で渡す。READMEはOpenAI、Anthropic、Geminiなどのホスト型プロバイダー、Ollamaなどのローカル環境、OpenAI互換エンドポイント等を挙げている。構成により必要なプロバイダーや認証情報は異なる。

## 実行条件

- READMEの対応表では、DockerはLinux（x86_64、ARM64）、macOS（Apple Silicon、Intel）、Windows（x86_64）に対応。pipと組み込みDBの対応状況はOSごとに異なり、Intel Macのpip利用にはhindsight-all-slimを使うよう案内されている。詳細条件は公式インストールガイドを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載のDocker例：1) OPENAI_API_KEYを設定する。2) `docker run -it --pull always --name hindsight --restart unless-stopped -p 8888:8888 -p 9999:9999 -e HINDSIGHT_API_LLM_API_KEY=$OPENAI_API_KEY -v hindsight-data:/home/hindsight/.pg0 images.hindsight.ai/hindsight:latest`を実行する。クライアント例ではPythonに`hindsight-client`をインストールし、`Hindsight`クライアントからretain、recall、reflectを呼び出す。README記載のURL一部は取得データで非公開化されているため、ここでは補完していない。

## 変更履歴

- 2026-12-14: 初回登録
