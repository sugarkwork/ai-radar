---
name: "Paper Theatre（纸上剧场）"
genre: "video-gen"
url: "https://github.com/limin112/paperX"
repo: "limin112/paperX"
license: "unknown"
stars: 410
language: "JavaScript"
created: "2026-12-05"
updated: "2026-12-05"
forks: 71
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 3228
archived: false
flags: ["unverified"]
risk_notes: "README記載の制作実績・所要時間・費用・性能は作者の報告で、独立検証はしていない。リポジトリ全体のMIT表記は確認できるが、収録素材ごとの利用条件が個別に示されているかはREADMEから確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130610915443634312"]
fetched_at: "2026-12-28T13:52:30.333282+00:00"
---

# Paper Theatre（纸上剧场）

## 出来ること

- 登場人物・場所・小道具を再利用し、ストーリーのデータに沿ってカメラ、動作、台詞を指定して動画をレンダリングする。READMEによると、同じ人物の衣装や表情を変えて複数の物語に登場させられ、スタイルファイルを切り替えて紙のコラージュ、水彩、水粉、クレヨン、色鉛筆の画風を選べる。素材ライブラリには13ストーリー、53キャラクター、37場所、414要素があると記載。

## 目的・背景

- 登場人物や場所を一度作って複数の物語で使い、ストーリーをデータとして記述して動画化する、紙人形劇の制作環境。

## 依存関係

- README記載の通常の動画生成にはNode.js 22以上、ローカルのChrome、PATH上のffmpegが必要。ナレーション生成はmacOS標準のsayを使うため、この工程はmacOSのみ対応。OpenCodeのSkillとStep 5を使う手順では、OpenCodeのインストール、StepFunのAPIキー、モデル指定が必要とREADMEに記載。

## 実行条件

- READMEのQuick Start手順はリポジトリをcloneし、npm install、npm startを実行する。展示ページは5183、スクリーンショットと動画生成用のサービスは5184で起動すると記載。ナレーション工程はmacOSのみ。キャラクターは正面向きのみで、新規キャラクター取込は人型または魚尾に限られ、四足動物には未対応。

対応言語: 入出力する自然言語の対応範囲はREADMEで明記されていない。READMEには中国語の説明と中国語のプロンプト例があるが、他言語対応を確定する根拠にはならない。（出典: https://github.com/limin112/paperX）
日本語対応: 日本語での入力・出力対応はREADMEで確認できない。（出典: https://github.com/limin112/paperX）

## 最短手順

- Node.js 22以上、Chrome、ffmpegを用意し、`git clone https://github.com/limin112/paperX`、`cd paperX`、`npm install`、`npm start`を実行。READMEの例では、`node tools/film.mjs story:snow-queen paper 1920`で動画を生成し、`node tools/voice.mjs snow-queen`でナレーション音声を作る。

## 変更履歴

- 2026-12-28: 初回登録
