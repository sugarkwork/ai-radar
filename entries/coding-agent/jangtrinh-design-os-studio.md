---
name: "DESIGN:OS Studio"
genre: "coding-agent"
url: "https://github.com/jangtrinh/design-os-studio"
repo: "jangtrinh/design-os-studio"
license: "unknown"
stars: 186
language: "Rust"
created: "2026-10-15"
updated: "2026-12-26"
forks: 28
open_issues: 608
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 100
size_kb: 586888
archived: false
flags: ["unverified"]
risk_notes: "READMEは0.6.0について、保存時に番号付きリストの書式が失われ、インスタンス上の継承または変数連動ペイントが固定値として書き込まれる既知問題を記載しています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131256412999491905"]
fetched_at: "2026-12-27T21:06:26.145498+00:00"
---

# DESIGN:OS Studio

## 出来ること

- 公式READMEによると、Studioは.figファイルを開いて編集・保存でき、ウィンドウなしのCLI操作やdesignos-mcp経由の操作にも対応します。Agentsパネルでは、利用者自身のClaude Code、Codex、Grok、Antigravity、Gemini CLIのサインインを使って、開いているファイル上でエージェントCLIを実行できます。Dev ModeはCSS、Tailwind、React、SwiftUI、UIKit、Compose、Android XML、HTML向けコードを表示します。

## 目的・背景

- 作者は、ローカルの.figファイルを扱い、エージェントCLIやローカルMCPサーバーから操作できるデザインスタジオとして説明しています。

## 依存関係

- READMEにはRust製でwgpuを使うとあります。エージェント連携には利用者自身のエージェントCLIと各CLIのサインインを使います。READMEはStudio自体にAPIキーは不要と説明しています。

## 実行条件

- READMEに記載されたGPU描画バックエンドはMetal、DirectX 12、Vulkanです。ヘッドレスキャプチャ向けにtiny-skia CPU rendererの記載もあります。OSの対応範囲や全依存関係は、確認できたREADME記載範囲では特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、ファイルを開くには `designos-studio <file>`、Agentsパネルを指定するには `designos-studio <file> --panel agents`、CLIでJSONを調べるには `designos <file> --inspect-json` を使います。

## 変更履歴

- 2026-12-27: 初回登録
