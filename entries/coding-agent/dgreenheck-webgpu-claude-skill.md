---
name: "WebGPU Three.js TSL Skill"
genre: "coding-agent"
url: "https://github.com/dgreenheck/webgpu-claude-skill"
repo: "dgreenheck/webgpu-claude-skill"
license: "unknown"
stars: 1293
language: "JavaScript"
created: "2026-01-23"
updated: "2026-04-10"
forks: 124
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 87
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "READMEには推奨Three.js r171+と記載される一方、「Last updated」はr183+への更新を示し、バージョン情報が一致していない。 README記載の互換性・ブラウザー条件は配布者の説明であり、独立確認していない。ライセンスはGitHub APIでunknownと計測されている一方、READMEはMIT Licenseと記載しており、登録上のライセンス状態に不一致がある。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Y0urDumble/status/2119456820758524021"]
fetched_at: "2026-11-22T13:32:42.853716+00:00"
---

# WebGPU Three.js TSL Skill

> 出典の確認日時: 2026-11-22 13:32 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude CodeのAgent SkillまたはCursorのルールとして、Three.jsのWebGPU renderer設定、TSLによるシェーダーとノードマテリアル、GPU計算シェーダー、ポストプロセス、カスタムWGSL統合を支援する。粒子システムやデバイス喪失時の復旧などの資料・例も含む。

## 目的・背景

- Three.jsのWebGPU対応アプリ開発に必要な知識や資料を、Claude CodeのSkill形式とCursorのプロジェクトルール形式で利用できるようにする。READMEではClaude向けskillsディレクトリを情報の基準とし、Cursorルールから同じ資料を参照すると説明している。

## 依存関係

- READMEのコード例は`three/webgpu`と`three/tsl`をインポートする。Cursorルールを別プロジェクトで使う場合、`.cursor/rules/`と参照先の`skills/webgpu-threejs-tsl/`の両方を配置する。

## 実行条件

- READMEはThree.js r171以降を推奨し、Chrome 113以降、Edge 113以降、Firefox（フラグ有効時）、Safari（WebGPU preview）を対象ブラウザーとして挙げている。これらはREADME記載の条件で、独立した動作確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは`/skill install webgpu-threejs-tsl@<your-github-username>/webgpu-claude-skill`でインストールするか、`skills/webgpu-threejs-tsl`をグローバルの`~/.claude/skills/`またはプロジェクトの`.claude/skills/`へコピーする。Cursorではリポジトリを開くか、別プロジェクトのルートへ`.cursor/rules/`と`skills/webgpu-threejs-tsl/`をコピーする。

## 変更履歴

- 2026-12-05: 初回登録
