---
name: "Video Studio kit"
genre: "video-gen"
url: "https://github.com/owlinthebarnai/video-studio-kit"
repo: "owlinthebarnai/video-studio-kit"
license: "unknown"
stars: 180
language: "JavaScript"
created: "2026-11-12"
updated: "2026-11-12"
forks: 39
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 142055
archived: false
flags: ["unverified"]
risk_notes: "READMEでは第三者コードは各自のライセンスに従うとされているが、本リポジトリのライセンスは確認できていない。macOSとLinuxは未テストと記載されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/CY160909/status/2122818060172320782"]
fetched_at: "2026-12-23T07:17:17.439496+00:00"
---

# Video Studio kit

## 出来ること

- READMEの説明では、ローカルWebアプリで109種類のスタイルから選び、プロンプトを入力すると、Claude Codeがシーンごとの時間・映像・ナレーション・画面テキストなどを含む台本を作成する。台本を編集し、音楽と任意の音声を選んで検証・生成し、MP4にまとめる。READMEによると、93スタイルには5秒のプレビューがあり、ローカル音声としてKokoroを利用する。

## 目的・背景

- READMEでは、複数の動画制作スキルをローカルの制作環境にまとめ、プロンプトから短いアニメーション動画を作るツールとして紹介されている。

## 依存関係

- README記載の要件はClaude Code（Claude ProまたはMaxプランでログイン）、Node.js 20以降、git、Python 3.10以降、PATH上のffmpeg、約3 GBの空き容量。Blender 4.2以降はBlender clay/toonスタイル用の任意要件で、利用時はBLENDER環境変数にパスを設定する。セットアップで依存パッケージ、ヘッドレスブラウザー、約340 MBのKokoro音声モデルを取得すると説明されている。

## 実行条件

- READMEの手順は、リポジトリをcloneしてディレクトリに移動し、`node setup.mjs`を実行する。全ての任意ソースリポジトリも取得する場合は`node setup.mjs --all`。起動後、Windowsでは`Start Video Studio.cmd`をダブルクリックし、macOS/Linuxでは`sh start-studio.sh`を実行する。アプリではスタイルとプロンプトを選び、台本を編集し、音声・音楽を選択して`Validate script & generate video`を実行する。READMEではWindows 11でテスト済み、macOS/Linuxは未テストとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone <this repo> video-studio-kit`を実行する。 2. `cd video-studio-kit`に移動する。 3. `node setup.mjs`を実行する。 4. Windowsでは`Start Video Studio.cmd`、macOS/Linuxでは`sh start-studio.sh`で起動する。 5. スタイルとプロンプトを選んで台本を生成・編集し、音楽や任意の音声を設定して動画生成を実行する。

## 変更履歴

- 2026-12-23: 初回登録
