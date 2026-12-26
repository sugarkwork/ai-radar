---
name: "Unity Agent Plugin"
genre: "coding-agent"
url: "https://github.com/Unity-Technologies/unity-agent-plugin"
repo: "Unity-Technologies/unity-agent-plugin"
license: "unknown"
stars: 769
language: "C#"
created: "2026-08-06"
updated: "2026-12-19"
forks: 83
open_issues: 5
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 54
size_kb: 2752
archived: false
flags: ["unverified"]
risk_notes: "READMEは、スキルがプロジェクトのスクリプト・シーン・アセットを直接変更し、Unity CLIが利用可能な場合はEditor内でC#を実行することがあると説明している。大きな変更の前にバージョン管理へコミットするよう案内している。README上のライセンス表記はUnity Companion Licenseへのリンクで、添付内容だけではライセンス条件を確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132581393574363148"]
fetched_at: "2026-12-26T13:47:08.405233+00:00"
---

# Unity Agent Plugin

## 出来ること

- Unity向けの `using-unity` スキルをコーディングエージェントに追加し、依頼内容に合うUnityスキルを選んで参照させる。READMEはClaude Code、Codex、Grok、Antigravity、GitHub Copilot CLIへの導入方法と、設定画面、ピクセルアートの表示、広告、IAP、タイルパレット、TextMeshPro、URP Render Graphなどの利用例を掲載している。多くのスキルはUnity CLI経由で開いているEditorを操作し、GameObject作成、インポート設定変更、C#実行、結果確認を行うとREADMEは説明している。

## 目的・背景

- Unityの文書化された実践方法に沿ったガイダンスを、Unityゲームの開発・運用作業でエージェントが参照できるようにする公式プラグイン。

## 依存関係

- READMEによると、多くのスキルはUnity CLIを利用してEditorを操作する。必要な場合、エージェントがCLIの有無を確認し、CLIとEditor通信用のUnityパッケージをインストールできる。Unity HubはCLIを自動インストールするようになったとREADMEに記載されている。

## 実行条件

- README記載の対応環境はUnity 6以降。プラグインの導入先としてClaude Code、Codex、Grok、Antigravity、GitHub Copilot CLIを案内している。Visual Studioではプラグインを直接インストールせず、スキルを手動配置する手順がある。GitHub Copilot CLIのプラグイン導入自体にCopilotプランは不要だが、スキルの利用にはプランが必要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するエージェントに応じてREADMEのInstall手順を実行する。Codexでは `codex plugin marketplace add Unity-Technologies/unity-agent-plugin`、続けて `codex plugin add unity@unity-agent-plugin`。インストール後、Unityプロジェクトで作業を依頼すると、エージェントが `using-unity` の一覧から適切なスキルを選ぶ。

## 変更履歴

- 2026-12-26: 初回登録
