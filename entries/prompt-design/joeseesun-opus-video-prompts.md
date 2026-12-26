---
name: "Opus 5.5 Video Prompts"
genre: "prompt-design"
url: "https://github.com/joeseesun/opus-video-prompts"
repo: "joeseesun/opus-video-prompts"
license: "unknown"
language: "unknown"
created: "2026-09-27"
updated: "2026-09-27"
archived: false
open_issues: 0
size_kb: 40
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文の「プロンプト703本」は、添付READMEの「18份完整提示词・54个公开案例」と一致しない。README上の件数を掲載情報として採用する。 投稿文の「703本」「418本分」「スター17,740・フォーク1,915」は、添付READMEの「18份完整提示词・54个公开案例」と測定値（スター1,474・フォーク153）に一致しない。READMEはSkillryでの再現や同じ結果が返ることを裏付けていない。README記載の作者・公開事例の説明や所要時間も独立確認していない。 GitHub APIでライセンスを確認できていません。"
stars: 1474
forks: 153
commits_30d: 0
commits_90d: 0
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tetumemo/status/2132241715453186354"]
fetched_at: "2026-12-26T22:48:35.806222+00:00"
---

# Opus 5.5 Video Prompts

## 出来ること

- READMEは、Claude Opus 5.5でコードから動画を作る公開事例とプロンプトを集めたリポジトリと説明している。READMEの案内では、HTML Canvas、p5.js、Three.js、Remotion、Manim、Blenderスクリプトなどの制作経路が挙げられている。速查表には18件のプロンプト項目があり、うち一部は個別ファイルへリンクしている。

## 目的・背景

- READMEによると、Opus 5.5自体は動画ファイルを直接出力せず、コードで各フレームを描画し、無頭ブラウザーで撮影してFFmpegでMP4にする例がある。公開された事例と作者本人が公開したプロンプト原文をまとめる目的としている。

## 依存関係

- READMEの一般的な手順ではClaude Code、Node.js、Chrome、FFmpegを挙げている。必要なツールは個別プロンプトや制作経路で異なる。

## 実行条件

- READMEの三分間手順は、Claude Codeを用意してOpus 5.5を選び、effortをhighまたはxhighに設定し、Node.js・Chrome・FFmpegを準備してプロンプトを貼り付ける流れ。これはREADMEの記述であり、環境での動作確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある短い例を選び、対応するプロンプトをClaude Codeに貼る。READMEは、生成コードのレンダリングやMP4化まで含めた手順例も案内している。

## 変更履歴

- 2026-12-26: 初回登録
