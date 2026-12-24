---
name: "vibe-hardware-skills"
genre: "coding-agent"
url: "https://github.com/aalobai1/vibe-hardware-skills"
repo: "aalobai1/vibe-hardware-skills"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 42
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2135916538658259261"]
fetched_at: "2026-12-24T03:59:33.753567+00:00"
---

# vibe-hardware-skills

## 出来ること

- READMEによると、ハードウェア開発向けに3つのSkillを収録。`hardware-studio`はBOM、CadQuery／trimeshを使うPython CAD、形状assertion、CDN不要のWebGL分解ビューア生成を扱います。`bambu-print`はBambu Studio CLIによるヘッドレス2段階スライス、既知のCLI XML修復、ベッドプレビュー画像抽出、印刷記録を扱います。`desk-bench`はUSBカメラ画像、MCPエンドポイント、BOM表示などを含みます。これらはREADMEに記載された機能で、独立した動作確認を示すものではありません。

## 目的・背景

- 作者は、Claude Code、Codex、Antigravityを使った実物ハードウェア試作向けに、自身が使うSkillと実行可能なスタータースクリプトを整理して公開したと説明しています。

## 依存関係

- README記載の例では、`hardware-studio`はCadQuery 2.8.0、`desk-bench`はmacOSでAVFoundationを使うSwiftカメラ補助スクリプト、Linux／WindowsではOpenCVを使います。`bambu-print`はBambu Studio CLIを利用します。

## 実行条件

- READMEでは、`hardware-studio`はmacOS／Linux／WindowsでPython 3.12と`uv`を使う例が示されています。`bambu-print`はmacOSでは標準パスのBambu Studioを使い、Linux／Windowsでは`--bambu-bin`と`--profiles-dir`の指定が必要です。`desk-bench`はmacOSでターミナルのカメラ許可が必要で、Linux／Windowsではカメラデバイス指定が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `npx skills add aalobai1/vibe-hardware-skills`。手動導入ではリポジトリをcloneし、各SkillをClaude Code、Codex、または汎用Agent Skillのディレクトリにsymlinkします。

## 変更履歴

- 2026-12-24: 初回登録
