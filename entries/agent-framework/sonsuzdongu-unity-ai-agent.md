---
name: "Sonsuzdongu Unity AI Agent (BYOK)"
genre: "agent-framework"
url: "https://github.com/sonsuzdongu/unity-ai-agent"
repo: "sonsuzdongu/unity-ai-agent"
license: "Apache-2.0"
stars: 5
language: "C#"
created: "2026-12-12"
updated: "2026-12-14"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 8101
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応サービスは作者の説明であり、独立した動作確認は未実施。READMEには機能紹介動画が「Video coming soon」とあり、個々の機能の再現性は確認できていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/nagi_aiwatch/status/2132056904604213265"]
fetched_at: "2026-12-27T01:29:27.646691+00:00"
---

# Sonsuzdongu Unity AI Agent (BYOK)

## 出来ること

- READMEによると、Unity Editor内のチャット指示でシーン構築、スクリプト作成・修正、ゲームの実行・テスト、アセット取り込み、3Dモデル・画像・音声の生成を行う。ClaudeやOpenAI互換サービス、Cloudflare、fal.ai、ElevenLabs、Tripo Studio、Blender、Poly Haven、Unity Asset Storeとの連携が記載されている。機能や連携先の動作は独立検証していない。

## 目的・背景

- Unityプロジェクト内でAIエージェントに作業を依頼するためのUnity Editor向けパッケージ。BYOK方式で、選択したサービスへのリクエストは利用者のアカウントに請求され、キーはUnityのEditorPrefsに保存され、プロジェクトやビルドには保存されないとREADMEに説明されている。

## 依存関係

- READMEにはNewtonsoft JSON、glTFast、meshopt decompressが依存関係として挙げられ、Unityが自動でインストールすると記載されている。

## 実行条件

- README記載の対応Unityバージョンは6.3または6.7。サービスごとの利用条件や料金はREADMEだけでは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UnityのPackage Managerで「Install package from git URL…」を選び、`https://github.com/sonsuzdongu/unity-ai-agent.git`を指定してインストールする。続いてmacOSはUnity › Settings › AI Agent、WindowsはEdit › Preferences › AI Agentから利用するキーを設定する。

## 変更履歴

- 2026-12-27: 初回登録
