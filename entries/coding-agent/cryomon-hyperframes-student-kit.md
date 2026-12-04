---
name: "HyperFrames Student Kit"
genre: "coding-agent"
url: "https://github.com/cryomon/hyperframes-student-kit"
repo: "cryomon/hyperframes-student-kit"
license: "unknown"
stars: 2
language: "unknown"
created: "2026-10-09"
updated: "2026-09-28"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 409251
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHubの取得済み情報で unknown。利用・再配布条件は確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Yarad_ai/status/2126411485404332200"]
fetched_at: "2026-11-28T22:33:23.195269+00:00"
---

# HyperFrames Student Kit

## 出来ること

- CodexまたはClaude Codeから動画編集を進めるためのスキルと補助ツールを収録。READMEには、無音・ミスのカット、文字起こしの調整、カット確認、字幕やB-rollを含む短尺動画制作、GSAPを使ったモーショングラフィックスの手順が記載されている。406件のドラフト用モーショングラフィックスカード、2種類のシーンテンプレート、12件の既存プロジェクトも含む。

## 目的・背景

- 作者は、映像素材を持ち込み、不要部分の整理、ストーリー設計、モーショングラフィックス制作を行うための再利用可能な動画編集キットとして説明している。READMEには完成例と、レビュー用ドラフトを作るためのプロンプト例が掲載されている。

## 依存関係

- README記載の基本ツールはNode.js 22以降、Git、FFmpeg（ffprobeを含む）、ChromeまたはChromium。npm ciとnpm run setupでセットアップする。デモはローカルGSAPを使用する。ElevenLabs、Whisper、Kie.aiは任意の文字起こし・生成サービスとして説明されており、利用時は各自のAPIキーや設定が必要。

## 実行条件

- READMEのデモ手順はnpm run demoの後、video-projects/demoでHyperFramesのlintとpreviewを実行し、確認後にrenderする流れ。初回レンダー時にHyperFramesがフォント代替をダウンロード・キャッシュする場合がある。短尺動画の検証コマンドや素材ごとの要件は、リンク先資料をこの確認では取得していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22以降、Git、FFmpeg（ffprobeを含む）、ChromeまたはChromiumを用意し、リポジトリでnpm ci、npm run setupを実行。デモはnpm run demo、続いてcd video-projects/demo、npx hyperframes lint、npx hyperframes previewで確認し、レビュー後にnpx hyperframes render --quality draft --output renders/demo.mp4を実行する。

## 変更履歴

- 2026-12-04: 初回登録
