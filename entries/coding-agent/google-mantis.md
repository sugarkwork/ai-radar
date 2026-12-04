---
name: "Mantis"
genre: "coding-agent"
url: "https://github.com/google/mantis"
repo: "google/mantis"
license: "Apache-2.0"
stars: 2926
language: "Python"
created: "2026-06-15"
updated: "2026-12-02"
forks: 252
open_issues: 20
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5017
archived: false
flags: ["malicious", "low-quality", "unverified"]
risk_notes: "README は自律生成コードを生成・実行し、不安定な動作や予期しない操作をする可能性があるため、隔離環境のみで使用するよう警告している。PR スキャン機能は実プロジェクトで未検証であり、マージゲートに使わないよう明記。 README は生成コードの実行に予期しない動作の可能性があるとして、隔離・制限環境での利用を求めている。GitHub Action による PR スキャンはライブプロジェクトでの end-to-end 実行が未確認で、マージ判定に使わないよう明記されている。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/jackluos3lpo/status/2128044576112038355"]
fetched_at: "2026-12-03T03:49:14.997748+00:00"
---

# Mantis

## 出来ること

- セキュリティ調査のためのスキル群と ADK 参照ハーネスを提供する。README では、脅威モデル作成、コード調査、脆弱性候補の調査・重複排除・批評、静的検証、環境に応じた再現、修正と修正確認、結果の評価、知見の蓄積を行う構成と説明されている。調査結果は専門家が手動で確認する必要がある。

## 目的・背景

- AI を利用したソフトウェア開発におけるセキュリティ作業を支援するツールキット。構成要素は、必要に応じて読み込む skills、適応可能な ADK ハーネス、PR を対象とする GitHub Action。README は AI による誤った発見やパッチの可能性を挙げ、報告前に専門家が確認するよう求めている。

## 依存関係

- README の前提は Python 3.12〜3.14 と venv。LLM 接続には Vertex AI、Gemini API、Anthropic、OpenAI、または OpenAI 互換エンドポイントのいずれかの認証情報を選ぶ。動的再現用のローカルサンドボックスイメージは Docker、Podman、Buildah が利用可能な場合に任意で構築され、利用できない場合は static-only にフォールバックすると説明されている。

## 実行条件

- Linux、WSL2、macOS が対象。Apple Silicon の macOS はローカル microVM サンドボックスに対応し、Intel macOS は static-only モードで動作すると README にある。ネイティブ Windows は非対応。自律生成コードを生成・実行するため、README は隔離・制限環境でのみ使用し、本番システム、機密データ、内部ネットワークにアクセスできるマシンでは実行しないよう警告している。GitHub Action の PR スキャンはライブプロジェクトで end-to-end 未実行であり、マージ判定に使わないよう記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README の手順では、まず `cd reference && ./install.sh` で環境を作り、`.venv/bin/python3 scripts/configure.py --auto` で設定する。必要に応じて `--model`、`--api-base`、`--sandbox static-only` を指定し、`configure.py --test --probe` で事前確認する。スキャンは `./run.sh /path/to/repo` または `./run.sh /path/to/file.py` で開始する。実行せずに記載した手順の要約である。

## 変更履歴

- 2026-12-04: 初回登録
