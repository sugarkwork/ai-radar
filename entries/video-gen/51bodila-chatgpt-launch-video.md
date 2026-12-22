---
name: "ChatGPT Launch Video"
genre: "video-gen"
url: "https://github.com/51bodila/chatgpt-launch-video"
repo: "51bodila/chatgpt-launch-video"
license: "MIT"
flags: ["unverified"]
risk_notes: "README記載の機能・手順は独立検証していません。実用性と再現性は未確認です。GPT-6.3 Astraや動画生成の品質に関する記述はREADME作者の説明です。"
stars: 31
forks: 0
open_issues: 0
size_kb: 23238
language: "unknown"
created: "2026-12-13"
updated: "2026-12-13"
archived: false
commits_30d: 19
commits_90d: 19
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2134193182690676803"]
fetched_at: "2026-12-22T12:26:32.108049+00:00"
---

# ChatGPT Launch Video

## 出来ること

- READMEによると、CodexにWebサイトのURLを渡し、サイトの画面や素材を取り込んで、HTMLとGSAPをMP4にレンダリングするローンチ動画制作を支援する。HyperFramesのスキル群と、このリポジトリのlaunch-videoスキルを組み合わせる。Three.js、Lottie、生成テクスチャなども制作時に利用できると説明されている。

## 目的・背景

- READMEは、動画のアイデアや構成、見た目、編集、音楽をエージェントに選ばせるためのディレクション資料と、作例、ツール、確認項目を提供すると説明している。サイト由来の主張を使うこと、他者の映像・音楽・ロゴを流用しないこと、レンダラーの仕様を守ることを制作上のルールとして挙げている。

## 依存関係

- README記載の導入手順では、Codex CLIまたはアプリとログイン済みアカウントが必要。HyperFramesにはNode.js 22.19以上、FFmpeg、ヘッドレスChromeが必要とされ、インストールプロンプトは各OSでの確認・導入を案内する。gitも確認対象。音楽カタログの利用にはHyperFramesへのサインインが必要とREADMEは説明している。

## 実行条件

- READMEはGPT-6.3 Astra向けに構成し、他のCodexモデルでも動作すると述べている。GPT-6.3 Astraを使う場合はCodexを最新に更新し、モデル選択で指定する手順を記載。OS別のセットアップ案内はmacOS、Windows、Linuxを含む。実際の対応範囲と動作は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexを動画作成先フォルダーで開き、READMEのセットアッププロンプトを貼り付ける。プロンプトはNode.js、npm、git、FFmpegを確認し、HyperFramesのコア・モーションスキル、LottieFilesのmotion-design、当リポジトリのlaunch-videoスキルを導入する。その後 `npx hyperframes doctor` を実行し、必要ならChromeをセットアップする。README記載の確認工程では一時フォルダーで `npx hyperframes init astra-test --skip-skills --non-interactive` と `npx hyperframes render astra-test --quality draft --output astra-test/test.mp4` を実行する。サイトから動画を作る際は `https://github.com/51bodila/chatgpt-launch-video` と対象サイトURLをCodexに渡し、20秒動画を依頼する例が示されている。

## 変更履歴

- 2026-12-22: 初回登録
