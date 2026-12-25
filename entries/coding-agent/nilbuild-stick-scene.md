---
name: "stick-scene"
genre: "coding-agent"
url: "https://github.com/nilbuild/stick-scene"
flags: ["unverified"]
risk_notes: "実用性・再現性は独立に未確認。描画の重なりや切れを検査する機能はREADMEの説明に基づく。"
repo: "nilbuild/stick-scene"
stars: 772
forks: 82
open_issues: 0
size_kb: 14416
language: "JavaScript"
created: "2026-11-15"
updated: "2026-11-16"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 28
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2136293352169779644"]
fetched_at: "2026-12-25T03:59:31.679134+00:00"
---

# stick-scene

## 出来ること

- READMEによると、プロジェクトを読み取り、棒人間の場面案を2〜3件提示し、選んだ案の描画、フレーム確認、ページへの追加を行う。クリック、ホバー、画面への表示時などに再生できる。

## 目的・背景

- 製品の動作を短い棒人間アニメーションで説明するエージェント向けSkill。コードレビュー、YAMLからJSONへの変換、CIなどの作例が紹介されている。

## 依存関係

- READMEでは各場面を依存関係のない単一のcanvasとして説明。ページへの組み込みにはruntime/stick.jsと場面ごとのJavaScriptを使用する。Skillを実行するエージェントの要件はREADMEに明記されていない。

## 実行条件

- Webページの静的ファイルとしてスクリプトを配置し、stick-scene要素を追加する。playにはview、click、hover、loop、idleを指定できる。動きを減らす設定では静止画を表示するとREADMEに記載されている。OSやバージョン要件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add nilbuild/stick-scene` でSkillをインストールする。
2. エージェントに `/stick-scene show that our CLI turns a YAML file into JSON` などと依頼する。
3. 手動で組み込む場合は runtime/stick.js と場面のJSを静的フォルダーにコピーし、READMEの `stick-scene` 要素とscriptタグの例を追加する。

## 変更履歴

- 2026-12-25: 初回登録
