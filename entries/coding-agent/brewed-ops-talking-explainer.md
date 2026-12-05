---
name: "Talking Explainer"
genre: "coding-agent"
url: "https://github.com/brewed-ops/talking-explainer"
repo: "brewed-ops/talking-explainer"
license: "unknown"
stars: 78
language: "Python"
created: "2026-11-02"
updated: "2026-11-02"
forks: 20
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 28367
archived: false
flags: ["unverified"]
risk_notes: "READMEは「任意の言語を指定できる」と述べていますが、対応言語の個別確認や日本語での動作確認は示されていません。ライセンスは取得済みのリポジトリ情報で不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/lumenxbt/status/2123898750494019842"]
fetched_at: "2026-11-22T14:27:33.743355+00:00"
---

# Talking Explainer

> 出典の確認日時: 2026-11-22 14:26 UTC ～ 2026-11-22 14:27 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Codeのスキルとして、話題の調査とナレーション原稿作成、録音音声の単語単位のタイミング抽出、絵コンテ作成、場面アニメーション、プレゼンターの口の動き・ポーズ・まばたきの同期、動画のレンダリングと同期確認を行うとREADMEは説明しています。1920×1080・60fpsの動画と、依頼時の縦長版を案内しています。

## 目的・背景

- 話者の録音に合わせて、説明用の短い文章や場面、キャラクターの動きを同期した解説動画を制作するためのClaude Codeスキルとして紹介されています。READMEのデモはコンピューター音声で作成した例だと説明されています。

## 依存関係

- README記載のツールはNode.js 20以降、Python 3.10以降（3.12推奨）、ffmpegです。Pythonパッケージとしてnumpy、pillow、scipy、faster-whisperをインストールする手順が掲載されています。動画エンジン用の補助スキルは`npx hyperframes skills update general-video hyperframes-animation media-use`で取得する案内です。

## 実行条件

- READMEによると、Claude Codeと有料Claudeプランが必要で、映画1本に1〜3時間かかる見込みです。Windows 10/11またはmacOS、約5 GBの空き容量が必要とされています。ナレーションにはElevenLabsの音声クローン（Starter以上）または静かな場所で録音した音声のどちらかが必要です。GPUがあると最終レンダリングが速くなるとの説明があります。これらはREADMEの記載であり、独立した実機検証ではありません。

対応言語: 作者はナレーション原稿について任意の言語を指定できると説明している。言語ごとの一覧や条件は記載されていない。（出典: https://github.com/brewed-ops/talking-explainer）
日本語対応: 作者の「任意の言語を指定できる」という説明はあるが、日本語を個別に挙げた記述や日本語での確認結果はREADMEにない。（出典: https://github.com/brewed-ops/talking-explainer）

## 最短手順

- READMEの案内では、必要ツールとPythonパッケージを導入し、Hyperframesの補助スキルを更新した後、リリースZIPを展開するかリポジトリを取得します。`install.mjs`のあるフォルダーで`node install.mjs`を実行してスキルを配置し、Claude Codeを再起動します。初回はブランド設定、音声経路、話し方、冒頭・締めの台詞、プレゼンターなどを設定し、その後は話題を指定して原稿用のMP3録音と絵コンテを確認する手順です。

## 変更履歴

- 2026-12-05: 初回登録
