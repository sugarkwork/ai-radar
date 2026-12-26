---
name: "Seedance 2.5 Video Director"
genre: "video-gen"
url: "https://github.com/liyue-aigc/seedance-2-5-video-director"
repo: "liyue-aigc/seedance-2-5-video-director"
license: "MIT"
flags: ["unverified"]
risk_notes: "投稿者が述べる「通常一度で成功」「AIらしさを大幅に軽減」という効果はREADMEで裏付けられておらず、独立確認もありません。READMEは生成結果の完全な一貫性を保証しないと説明しています。"
stars: 984
forks: 119
open_issues: 2
size_kb: 43
language: "Python"
created: "2026-08-18"
updated: "2026-08-26"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2132140236432093393"]
fetched_at: "2026-12-26T23:27:13.748966+00:00"
---

# Seedance 2.5 Video Director

## 出来ること

- Dreamina／即梦 Seedance 2.5向けに、動画の企画・素材・既存プロンプトなどを、実行可能な動画台本、演出案、診断結果、コピーして使えるプロンプトに整理するSkillです。READMEには通常動画、Long Video、動画の続き生成、Smart Edit、分鏡アニメーション、人物の一貫性、音声同期、プロンプトの衝突診断などのモードが記載されています。Skill自体は文章を出力し、動画生成タスクの自動送信や生成結果の保証はしません。

## 目的・背景

- Seedance 2.5向けの動画演出やプロンプト作成を支援する、第三者作成のAgent Skillです。READMEはByteDance、Dreamina、即梦の公式プロジェクトではないと明記しています。

## 依存関係

- 推奨の一行インストールにはNode.jsと、npmに付属するnpxを使います。Skill本体はnpm依存パッケージとして導入するものではないとREADMEに説明があります。手動導入ではGitを使います。

## 実行条件

- README記載の一行インストールはWindows、macOS、Linuxに対応し、CodexのAgent Skillsディレクトリへ導入します。導入後はCodexセッションを開き直してSkill名を呼び出します。Skillは企画・台本・診断・プロンプトの文章を作成し、生成モデルのランダム性があるため、出力動画の品質や一貫性は保証されません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.jsがある環境で `npx skills add liyue-aigc/seedance-2-5-video-director -g -y` を実行します。
2. Codexセッションを開き直します。
3. `使用 $seedance-2-5-video-director` と依頼し、動画の長さ、画角、素材、展開、音声などの条件を伝えます。
4. 既存プロンプトの診断だけ、または最終プロンプトだけを求める使い方もREADMEに例示されています。

## 変更履歴

- 2026-12-26: 初回登録
