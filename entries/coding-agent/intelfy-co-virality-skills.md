---
name: "Virality skills"
genre: "coding-agent"
url: "https://github.com/Intelfy-Co/virality-skills"
flags: ["unverified"]
risk_notes: "READMEによるとUI packライブラリは一時オフラインで、skillのスクリプトは結果の代わりに案内を表示します。README末尾は途中で切れており、以降の記載は確認できていません。効果の独立検証はありません。"
repo: "Intelfy-Co/virality-skills"
stars: 681
forks: 46
open_issues: 0
size_kb: 158
language: "Python"
created: "2026-12-11"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 19
commits_90d: 19
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132800475435012312"]
fetched_at: "2026-12-26T11:15:31.975342+00:00"
---

# Virality skills

## 出来ること

- Roblox向けの4つのAgent Skillsを収録。ゲームのサムネイル・アイコン案の作成、ゲームプレイ動画からの進行CSV抽出と調整、VFXの検索・取得・ゲームへの組み込み、ゲームUIのプレビューとFigmaで編集可能なレイヤー作成を扱います。READMEではUI Packsのライブラリは一時利用不可とされています。

## 目的・背景

- READMEでは、Agent Skills対応エージェントからRobloxのゲーム分析、サムネイル制作、UI作成、VFX利用を行うためのスキル集として説明されています。紹介されている機能・効果はREADMEの記述に基づき、独立した動作確認はありません。

## 依存関係

- README記載では、intelfy-vfxとroblox-gameplayのスクリプトはPython 3.10以降と標準ライブラリを使用します。ゲームプレイ分析はNAAG Studio APIまたはローカルモデルを選択でき、VFX APIはアカウントやAPIキー不要とされています。サムネイル生成ではGemini APIキーとNano Banana Proが推奨されています。

## 実行条件

- READMEではClaude Codeのプラグインまたは個人用skillとして導入でき、Agent Skillsを読む他のエージェントではskills/内の対象フォルダを配置して利用すると説明されています。ゲームプレイ分析のAPI利用にはDiscordでの参加・サインインとトークン、またはWebサイトへの動画アップロードが必要です。VFX APIにはIPごとに全エンドポイント合計でローリング1分あたり10リクエストの上限があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude CodeではREADME記載の`/plugin marketplace add Intelfy-Co/virality-skills`、続けて`/plugin install virality-skills@virality-skills`で導入します。VFX検索はskillフォルダから`python3 scripts/vfx.py search "glowing ice punch" --limit 3`を実行し、取得例は`python3 scripts/vfx.py fetch 4709 --asset flipbook clean luau --out <保存先>`です。

## 変更履歴

- 2026-12-26: 初回登録
