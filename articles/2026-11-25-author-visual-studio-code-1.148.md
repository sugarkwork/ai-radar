---
name: "Visual Studio Code 1.148 リリースノート：エージェント向け隔離環境とリモート作業の改善"
genre: "coding-agent"
url: "https://code.visualstudio.com/updates/v1_148"
published: "2026-11-25"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2126564245558935911"]
fetched_at: "2027-01-02T06:30:41.521791+00:00"
---

# Visual Studio Code 1.148 リリースノート：エージェント向け隔離環境とリモート作業の改善

## テーマ

- VS Code 1.148のエージェント作業向け更新。Agent Hostの応答開始、Dev Containerによる隔離環境、リモート環境ごとのsandbox設定、作業中のスリープ抑止、worktree整理、MCP Appsの表示などを扱う。

## 著者の主張

- Microsoftは、前Stable版に比べAgent Hostの応答開始が平均30%速くなったと報告している。また、設定を有効にすると、エージェントセッションからDev Containerを作成して新しい隔離セッションで作業を続けられるとしている。公式ノートは、Dev Container作成とsandbox profilesをExperimental、keep-awakeをPreviewと表示する。

## 裏取り・注意点

- 公式リリースノートで確認できる手順・設定: Dev Container作成は `chat.agentHost.devContainer.environments.enabled`、既存セッションからのhandoffは `chat.agentHost.devContainer.handoff.enabled` を有効にする。UbuntuコンテナはDockerのあるローカル環境または接続済みSSH host、WSL distribution、Dev Tunnelで作成可能と説明されている。sandbox profilesは `chat.agent.sandbox.profiles.enabled`、keep-awakeは `sessions.keepAwakeWhileWorking`。Agent Host Protocol 1.1.0にはTCP port forwarding、セッション間のチャット移動、チャットごとのharness選択、SkillsのMCP表現、partial readsとHTTPS interoperabilityが記載される。これらはリリースノートの記述であり、独立した実機検証ではない。30%という性能値もMicrosoftの報告値。記事にある具体的な設定・操作は掲載するが、環境ごとの実用性や再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Microsoft, “Visual Studio Code 1.148” (2026-11-25), https://code.visualstudio.com/updates/v1_148

## 変更履歴

- 2027-01-02: 初回登録
