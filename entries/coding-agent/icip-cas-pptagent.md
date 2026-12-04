---
name: "PPTAgent Skill"
genre: "coding-agent"
url: "https://github.com/icip-cas/PPTAgent"
repo: "icip-cas/PPTAgent"
license: "MIT"
stars: 5291
language: "Python"
created: "2025-01-04"
updated: "2026-11-23"
forks: 629
open_issues: 17
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 5
size_kb: 206912
archived: false
flags: ["unverified"]
risk_notes: "Atria Dawn Previewや視覚レビュー用APIの利用条件・料金は、README内の案内だけでは確認できない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/AIExplorerTim/status/2120366417157697769"]
fetched_at: "2026-12-01T09:49:54.880583+00:00"
---

# PPTAgent Skill

## 出来ること

- コーディングエージェントから編集可能なPowerPointデッキを作成・改訂し、レンダリング画像を視覚レビューしてPPTXとして出力するワークフローを提供する。READMEではClaude Code、Codex、OpenCodeに対応するSkillとして案内されている。

## 目的・背景

- 従来版の実行環境や論文の再現には、READMEが指定する固定版を使うよう案内している。EMNLP 2025版はv0.2.0、DeepPresenterはv1.1.38。現行開発ブランチのSkillは、コーディングエージェントでのデッキ作成・視覚レビュー・出力を案内している。

## 依存関係

- README記載のSkill導入要件はClaude Code、Codex CLIまたはOpenCode、uv、npm、PATH上のlibreoffice。macOSではGoogle Chromeも必要。READMEのDebian/Ubuntu向けシステム依存はnpmとlibreoffice-impress、macOS向けはNode.js、LibreOffice、Google Chrome。Skillの依存関係はPython 3.12の仮想環境にrequirements.txtから導入し、PlaywrightでChromiumをインストールする。

## 実行条件

- READMEの案内ではLinux（WSLを含む）またはmacOSで動作させる。Skillを配置したリポジトリはインストール後も保持する。Atriaを用いる例ではAtria APIキーが必要で、視覚レビューには別途マルチモーダル視覚モデルのAPI設定を行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、skills/pptagentでPython 3.12の仮想環境を作成、requirements.txtを導入してPlaywrightのChromiumをインストールする。scripts/install.py --client claude|codex|opencode で利用クライアントに登録し、scripts/pptagent.py doctorで確認する。Atriaを使う例ではクライアント設定とAPIキーを用意してから、エージェントにpptagent Skillでスライド作成を依頼する。

## 変更履歴

- 2026-12-04: 初回登録
