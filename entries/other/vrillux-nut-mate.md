---
name: "nut-mate"
genre: "other"
url: "https://github.com/Vrillux/nut-mate"
repo: "Vrillux/nut-mate"
license: "MIT"
stars: 86
language: "JavaScript"
created: "2026-12-23"
updated: "2026-12-31"
forks: 8
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 52896
archived: false
flags: ["unverified"]
risk_notes: "寸法精度、印刷後のねじやベアリングの動作、README記載の印刷条件による再現性は独立に確認していない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/hsianghui/status/2139035141364486364"]
fetched_at: "2027-01-02T05:06:20.230213+00:00"
---

# nut-mate

## 出来ること

- READMEによると、ISOメートルねじ、UNC・UNF、台形ねじ、ねじ棒、ナット、ワッシャー、ベアリング等を生成し、STL・3MF・STEP形式で出力できる。JointタブではSTLモデルを二分し、片側にねじスタッド、もう片側に対応する穴を加える。READMEはブラウザ上で動作し、英語・イタリア語・フランス語・スペイン語・ドイツ語に対応すると説明している。これらの機能・性能はREADMEの記述であり、独立検証はしていない。

## 目的・背景

- READMEは、大きすぎるモデルや二分して印刷したいモデルをねじで再結合できるようにする用途を挙げている。また、ねじ部品やベアリングを印刷向けのクリアランス設定で生成する機能を説明している。

## 依存関係

- READMEのローカル実行手順は、プロジェクトを取得してブラウザでindex.htmlを開く方法、またはPython 3の簡易HTTPサーバーを使う方法を示している。追加の依存関係はREADME記載範囲では確認できない。

## 実行条件

- READMEによると、ブラウザで利用でき、インストール不要。ローカルではindex.htmlをブラウザで開くか、`python3 -m http.server 8080`を実行してローカルサーバーから開く。READMEはモデルが利用者のコンピューター上に留まると述べている。

対応言語: READMEによると、設定・説明・警告・ファイル名のUIは英語、イタリア語、フランス語、スペイン語、ドイツ語に対応。（出典: https://github.com/Vrillux/nut-mate）
日本語対応: README記載のUI対応言語は英語、イタリア語、フランス語、スペイン語、ドイツ語。日本語対応はREADMEに記載がなく不明。（出典: https://github.com/Vrillux/nut-mate）

## 最短手順

- README記載のローカル手順：プロジェクトを取得し、`index.html`をブラウザで開く。簡易サーバーを使う場合はプロジェクトのディレクトリで`python3 -m http.server 8080`を実行し、ブラウザでローカルサーバーを開く。ねじ継手を作る場合はJointタブにSTLを読み込み、カット位置を調整して出力する。

## 変更履歴

- 2027-01-02: 初回登録
