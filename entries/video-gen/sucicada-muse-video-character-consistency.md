---
name: "muse-video-character-consistency"
genre: "video-gen"
url: "https://github.com/SuCicada/muse-video-character-consistency"
repo: "SuCicada/muse-video-character-consistency"
stars: 8
forks: 2
open_issues: 2
size_kb: 50149
language: "unknown"
created: "2026-12-21"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/Yarad_ai/status/2136212648832483363"]
fetched_at: "2026-12-25T06:15:28.783042+00:00"
---

# muse-video-character-consistency

## 出来ること

- キャラクターの髪・目・衣装・装飾などの5〜7個の特徴を固定し、各ショットのプロンプト冒頭に同じ特徴記述を挿入するエージェント用スキル。プロフィールに基づくネガティブプロンプトの作成と、動画の開始・中間・終了フレームの特徴照合も手順に含む。

## 目的・背景

- 複数ショットのAI動画で髪色や髪型、装飾などが変化する問題を抑えることを目的とする。作者はMuse Video 2などの参照画像を使う動画モデルを対象としている。READMEには3シーンのAI生成デモが掲載されている。

## 依存関係

- 単一のSKILL.mdとして配布。導入方法としてskills CLIまたはエージェントのskillsディレクトリへのcloneが案内されている。動画生成には参照画像を扱う動画モデルを利用する構成。

## 実行条件

- READMEではエージェントのskillsディレクトリへの配置に対応し、ビルドは不要とされている。対応エージェントの個別名称、OS、動画生成サービスの料金や認証条件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add SuCicada/muse-video-character-consistency` で導入する。2. 左右の指定を含む5〜7個の特徴をプロフィールにまとめる。3. 正面・側面・全身の参照画像を作り、全特徴を確認する。4. 各ショットの先頭に同一の特徴記述を置き、プロフィールからネガティブプロンプトを作る。5. 開始・中間・終了フレームを特徴ごとに照合して採否を決める。

## 変更履歴

- 2026-12-25: 初回登録
