---
name: "lil-gui"
genre: "other"
url: "https://github.com/georgealways/lil-gui"
repo: "georgealways/lil-gui"
license: "MIT"
stars: 1686
language: "JavaScript"
created: "2019-07-30"
updated: "2025-10-12"
forks: 72
open_issues: 19
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2740
archived: false
flags: ["unverified"]
risk_notes: "投稿は照明・影・霧・材質の調整に使えると述べているが、READMEの例は一般的な値の編集であり、Three.js連携の専用手順や個別の画質効果はこの資料では確認できない。リポジトリの実測コミット数は直近30日・90日とも0。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2139051700703105264"]
fetched_at: "2027-01-01T19:02:42.019386+00:00"
---

# lil-gui

## 出来ること

- Web向けのコントロールパネルを作成し、真偽値、関数、文字列、数値を操作できる。数値の範囲指定でスライダーを作り、配列や名前付き値で選択肢を作れる。色選択や値変更時のコールバックにも対応する。投稿者はThree.jsの照明・影・霧・材質パラメーターをスライダーで調整する用途を紹介している。

## 目的・背景

- READMEは、Web上のコントロールパネルを提供し、多くのプロジェクトでdat.guiの置き換えとして使えると説明している。

## 依存関係

- README添付資料から依存関係の詳細は確認できない。

## 実行条件

- READMEはWeb向けライブラリとして説明している。対応ブラウザーや具体的な実行環境の条件は添付資料に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `import GUI from 'lil-gui';`で読み込み、`const gui = new GUI();`でパネルを作成する。対象オブジェクトとプロパティを`gui.add(...)`へ渡す。数値の最小値・最大値を渡すとスライダーを追加でき、`gui.addColor(...)`で色選択を作成できる。

## 変更履歴

- 2027-01-01: 初回登録
