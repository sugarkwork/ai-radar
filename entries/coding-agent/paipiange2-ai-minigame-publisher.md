---
name: "ai-minigame-publisher"
genre: "coding-agent"
url: "https://github.com/paipiange2/ai-minigame-publisher"
repo: "paipiange2/ai-minigame-publisher"
license: "MIT"
stars: 214
language: "JavaScript"
created: "2026-12-26"
updated: "2026-12-26"
forks: 26
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 278
archived: false
flags: ["unverified"]
risk_notes: "13プラットフォームへの対応や投稿・審査フローの実用性はREADMEの記載に基づくもので、独立した動作確認は未実施。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/yttySs/status/2137413986878660668"]
fetched_at: "2026-12-28T05:32:33.279675+00:00"
---

# ai-minigame-publisher

## 出来ること

- READMEでは、H5、Canvas 2D、Three.js、抖音、Roblox、Meta、Godot、Cocos、Laya等のゲーム工程を検出し、13プラットフォーム向けに公開作業を補助すると説明されています。7プラットフォームは公式CLIまたはAPIでの検証・パッケージ作成・プレビュー送信・確認後の審査提出に対応すると記載。3プラットフォームは規定パッケージと`launchpad.html`を生成し、残る3プラットフォームはソースアーカイブと`HANDOFF_GUIDE.md`を作成します。

## 目的・背景

- 複数のゲーム配信先ごとに異なる公開手順やパッケージ要件への対応を、AI Agentからまとめて進めるためのSkillとして紹介されています。

## 依存関係

- READMEの記載ではNode.js 18以上が必要で、第三者npm依存はありません。各プラットフォームの公式CLIや認証が必要な場合があり、Roblox・MetaのAPIでは環境変数から認証情報を読み取ると説明されています。

## 実行条件

- WindowsではPowerShellの`install.ps1`、macOS/Linuxでは`install.sh`で導入する手順が記載されています。Node.js 18以上が必要です。SkillはAI Agentから利用でき、付属のNode.jsスクリプトをCLIから直接実行する方法もあります。インストール先は通常`~/.agents/skills/ai-minigame-publisher`で、Claude Codeがある場合は`~/.claude/skills/ai-minigame-publisher`にも同期するとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順では、対象ゲームのプロジェクトディレクトリでAI Agentに「一键发布我的小游戏」などと依頼します。CLIを直接使う場合は、まず`node ~/.agents/skills/ai-minigame-publisher/scripts/publish.mjs list`で対象一覧を表示し、`pack`でパッケージを作成できます。公開実行例では`run ... --execute`でプレビュー／草稿を送り、正式な審査提出には`--confirm-submit`を付ける形です。これらの手順と機能説明はREADMEに基づき、独立した実行確認はしていません。

## 変更履歴

- 2026-12-28: 初回登録
