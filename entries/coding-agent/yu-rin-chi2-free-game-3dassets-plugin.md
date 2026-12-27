---
name: "Free Game 3D Assets — Agent Skill & CLI"
genre: "coding-agent"
url: "https://github.com/Yu-Rin-Chi2/free-game-3dassets-plugin"
repo: "Yu-Rin-Chi2/free-game-3dassets-plugin"
license: "CC0-1.0"
stars: 0
language: "TypeScript"
created: "2026-11-23"
updated: "2026-12-12"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 46
archived: false
flags: ["unverified"]
risk_notes: "素材がすべてCC0 1.0であることや生成AI利用素材の存在はREADMEの記載に基づく。個々の配布素材ページや規約は確認していないため、素材ごとの権利条件はREADME記載以上に確認できていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/CY160909/status/2131906194164121780"]
fetched_at: "2026-12-27T06:36:32.208983+00:00"
---

# Free Game 3D Assets — Agent Skill & CLI

## 出来ること

- エージェント向けSkillとCLIでFree Game 3D Assetsを検索し、3Dモデル、PBRマテリアル、デカール、MatCap、スカイボックスをプロジェクトへ保存する。READMEには、検索語や素材種別、出力形式を指定する例がある。Claude Code、Codex、Cursor、Gemini CLIなどでの利用を案内している。

## 目的・背景

- 素材探しや商用利用条件の確認にかかる手間を減らし、エージェントから素材を探してプロジェクトへ取り込めるようにすることを目的としている。

## 依存関係

- CLIの実行にはNode.js 18.18以上が必要。導入手順ではSkills CLIを使う方法、Claude Codeプラグイン、Skillフォルダの手動コピーも案内されている。

## 実行条件

- READMEは`npx skills add Yu-Rin-Chi2/free-game-3dassets-plugin`による導入と、`npx -y freegame3d@1 --version`によるCLI確認を案内している。Node.js 18.18以上が必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: READMEの説明では、掲載素材はCC0 1.0 Universal。（出典: https://github.com/Yu-Rin-Chi2/free-game-3dassets-plugin）
商用利用: READMEの説明では商用利用可。作品での利用と素材自体の再配布も許可と記載されているが、個々の配布ページの条件は確認していない。（出典: https://github.com/Yu-Rin-Chi2/free-game-3dassets-plugin）
クレジット表記: 配布サイトの全3Dアセット（モデル、PBRテクスチャ、デカール、MatCap、Skybox）はクレジット表記不要。2026-12-27確認。（出典: https://3d.freegameui.net/）
対応ファイル形式: 配布サイトの3DモデルはFBXおよびGLB形式に対応。リポジトリREADMEのCLI例ではGLBを標準形式、FBXをZIPパッケージとして案内。2026-12-27確認。（出典: https://github.com/Yu-Rin-Chi2/free-game-3dassets-plugin）

## 最短手順

- Node.js 18.18以上を確認し、`npx skills add Yu-Rin-Chi2/free-game-3dassets-plugin`を実行する。続けて`npx -y freegame3d@1 --version`でCLIを確認し、エージェントに素材の種類と保存先を指定して依頼する。例: `Find a wood PBR texture and put it in assets/textures/.`

## 変更履歴

- 2026-12-27: 初回登録
