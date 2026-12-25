---
name: "Blender Visual for Codex"
genre: "coding-agent"
url: "https://github.com/HSqure/blender-visual-codex-plugin"
flags: ["unverified"]
risk_notes: "READMEのライセンス表記はMITNC-1.0（MIT + NO CLAUDE）。LICENSE本文は未確認のため、具体的な利用制限は不明。Windows以外の導入条件はREADMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "HSqure/blender-visual-codex-plugin"
stars: 1
forks: 0
open_issues: 0
size_kb: 4381
language: "Python"
created: "2026-12-12"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 20
commits_90d: 20
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133502476481691788"]
fetched_at: "2026-12-25T05:31:07.783254+00:00"
---

# Blender Visual for Codex

## 出来ること

- BlenderとPlasticityのモデルを頂面・正面・右側面・軸測図で表示する。部品を選択し、領域や位置に批注を付けて、部品名とともにCodexへ渡せる。ビューアのモデルアクセスは読み取り専用。Plasticityでは工程線図のプレビューから各ビューポートのネイティブベクター図へ切り替わり、ズームに応じて細部を表示する。READMEによると工程線図はSolidのみ対応する。

## 目的・背景

- CAD・3Dモデルの設計レビューで、指摘対象の部品や位置をCodexと共有するための第三者製プラグイン。著者はBlender Foundation、OpenAI、MCP for Blenderとの提携関係がないと説明している。モデル編集には別途編集用ツールが必要。

## 依存関係

- Codex CLI、uv、Python 3.11以上。ソースからの導入にはNode.js 22とnpmも必要。Blender用にはMCP for Blenderのaddon.pyを別途導入する。Plasticity用にはPlasticityMCPを構築し、Node.jsで起動するMCPサーバーを設定する。ビューアはThree.jsとWebGL 2を利用し、WebGL非対応環境では画像プレビューを使用する。

## 実行条件

- Windows向け1.4.0事前構築パッケージが案内されている。README記載のPlasticity実測版は26.1.3。対象のBlenderまたはPlasticityを起動したまま使用する。BlenderのMCPポートはスクリプト実行権限を持つため、著者はループバック限定を推奨している。実体スナップショットにはOpenGL 3.3が必要。ネイティブ曲面データがない場合はSTLにフォールバックし、一部の辺が欠落する可能性がある。批注と画像は768×768のスナップショットを使用する。レビュー引用や画像はローカルに保存され、MCP経由でホストクライアントへ渡される。トークン入りビューアURLは共有しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Codex CLI、uv、Python 3.11以上を用意し、Windows版ZIPを展開する。2. install.ps1のあるディレクトリでPowerShellを開き、`.\install.ps1`、`codex mcp list`を実行する。blender-visualが一覧に出たらCodexを再起動する。3. BlenderではREADME指定のaddon.pyをディスクからインストールして有効化し、NキーのサイドバーからConnect to MCP serverを押す。PlasticityではPlasticityMCPを設定し、native_launchとnative_connectで接続する。4. CodexでBlender Visualを選び「Blenderの四視図を開いて」または「Plasticityの四視図を開いて」と入力する。5. 部品を選択して領域または位置を注釈し、対話に添付する。添付機能がない場合はレビュー引用をコピーしてCodexに貼り付ける。

## 変更履歴

- 2026-12-25: 初回登録
