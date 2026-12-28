---
name: "mcpvfs"
genre: "mcp-server"
url: "https://github.com/pandacooming/mcpvfs"
repo: "pandacooming/mcpvfs"
license: "unknown"
stars: 1
language: "Go"
created: "2026-12-23"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 6030
archived: false
flags: ["unverified"]
risk_notes: "READMEのプライバシー保護や秘匿情報の検出・マスキングに関する効果は作者の説明であり、独立検証は未確認。READMEのライセンスバッジはApache 2.0を示すが、取得済み情報ではLICENSE本文を確認できず、ライセンス欄の確定はできない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2137498046757790119"]
fetched_at: "2026-12-28T16:16:03.343255+00:00"
---

# mcpvfs

## 出来ること

- MCPサーバーを読み取り専用のローカルファイルシステムとしてマウントするGo製ツール。READMEでは、MCPツールの応答をローカルファイルへ退避する設定、JSON内の秘匿情報・個人情報のマスキング、ツール呼び出しの許可・拒否や承認、監査ログを説明している。

## 目的・背景

- 作者は、MCPのツール定義や大量の応答データがクラウドLLMのコンテキストへ送られることを避け、データをローカル側で扱う目的を掲げている。プライバシー保護やマスキングの実効性はREADMEの作者説明で、独立検証は未確認。

## 依存関係

- README記載のビルド方法はGo 1.25以上。Linuxではpure-Go FUSE、macOSでは組み込みのNFSv3を利用すると説明されている。HomebrewまたはGitHub Releasesのバイナリを使う方法も掲載。

## 実行条件

- READMEはmacOSとLinuxのamd64・arm64向けバイナリを案内。macOSではNFSv3、LinuxではFUSEを使用し、`--backend dir`のフォールバックも記載されている。対応するエージェントとしてClaude Code、Codex CLI、Cursorが挙げられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`./mcpvfs mount --private --audit-log /tmp/mcp-audit.jsonl stdio:// /tmp/mcp-demo -- python3 testdata/mock_mcp.py`でマウントし、別の端末から`/tmp/mcp-demo/tools/list_customers --count 1`のようにツールを呼び出す。実際のMCPサーバーへ接続する場合は、READMEの各レシピにある接続設定を参照。

## 変更履歴

- 2026-12-28: 初回登録
