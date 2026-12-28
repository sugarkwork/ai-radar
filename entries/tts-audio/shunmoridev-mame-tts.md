---
name: "mame-tts"
genre: "tts-audio"
url: "https://github.com/shunmoridev/mame-tts"
repo: "shunmoridev/mame-tts"
flags: ["unverified"]
risk_notes: "READMEは音響モデルがchibi-tts由来で、学習データの出所も考慮して商用利用を利用者自身で判断するよう記載しています。基礎となる音声データの内訳はREADME上で公開されていません。性能値は作者記載の評価であり、独立実測ではありません。"
stars: 25
forks: 0
open_issues: 10
size_kb: 802
language: "JavaScript"
created: "2026-12-26"
updated: "2026-12-26"
archived: false
license: "Apache-2.0"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/alfredplpl/status/2137424674741215660"]
fetched_at: "2026-12-28T20:43:51.522364+00:00"
---

# mame-tts

## 出来ること

- 日本語・英語のテキスト音声合成に対応。READMEによると、4種類の音声、ストリーミング／一括合成、アクセント・ピッチ・音素継続長の編集が可能です。ブラウザとNode.jsで利用でき、CLIではWAV生成と読みの確認ができます。

## 目的・背景

- 作者は、chibi-ttsを使ったことをきっかけにTTSエンジンの小型化を試みたと説明しています。README記載では、知識蒸留、重み共有、4bit量子化を使い、音響モデルを小型化しています。日本語の読みの正解率はREADME記載の評価で79.6%で、作者は読みの精度を優先する場合にchibi-ttsも検討するよう案内しています。

## 依存関係

- READMEは実行時に外部依存がないと説明しています。npmからGitHubリポジトリを指定して導入する手順が掲載されています。

## 実行条件

- ブラウザまたはNode.jsで利用できます。CLIはNode.js 20.12以降。ブラウザではUIスレッドのブロッキングを避けるためWeb Worker上での実行を推奨しています。esbuildではモデルファイルを出力先から見て../models/に配置する必要があるとREADMEに記載されています。

対応言語: 音声合成の入力は日本語と英語。英語のみの文は英語発音、日本語文中の英単語はカタカナ読みとREADMEに記載されています。日本語・英語以外の文字体系には対応していないとの制限も記載されています。（出典: https://github.com/shunmoridev/mame-tts）
日本語対応: 日本語のテキスト音声合成に対応。READMEでは日本語G2Pによる読み・アクセント推定と、音響モデルの読み正解率評価を説明しています。`heart`と`michael`は日本語音声で学習されていないが、日本語合成自体は可能とされています。（出典: https://github.com/shunmoridev/mame-tts）

## 最短手順

- Node.jsプロジェクトで`npm install github:shunmoridev/mame-tts`を実行し、`import { load } from "mame-tts";`で読み込みます。`const speaker = await load();`で初期化し、`speaker.speak("こんにちは。", { voice: "mio", speed: 1 })`で一括合成できます。

## 変更履歴

- 2026-12-28: 初回登録
