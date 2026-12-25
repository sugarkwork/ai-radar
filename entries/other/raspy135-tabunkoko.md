---
name: "TabunKoko"
genre: "other"
url: "https://github.com/raspy135/TabunKoko"
repo: "raspy135/TabunKoko"
license: "unknown"
stars: 21
language: "Python"
created: "2026-12-24"
updated: "2026-12-25"
forks: 6
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 246
archived: false
flags: ["unverified"]
risk_notes: "READMEは商用利用不可と記載。視線機能はUniGazeに依存し、マルチモニター対応は作者が実機ではなくシミュレーションで試した実験的機能と説明している。READMEにある機能・プライバシーの記述は独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/studio_yebisu/status/2136358292070998476"]
fetched_at: "2026-12-25T13:31:07.475482+00:00"
---

# TabunKoko

## 出来ること

- READMEによると、通常のWebカメラを使って視線付近にクリック用の文字ヒントを表示し、Right Altに続けて文字キーを押すと対象をクリックする。手ジェスチャーではウィンドウ切替、Windows UI Automationで公開された編集可能フィールドへの移動、視線ポインター操作ができると説明されている。

## 目的・背景

- Webカメラだけでは見ているボタンを正確に特定できないため、視線で候補範囲を絞り、キー入力で対象を選ぶ設計とREADMEは説明している。

## 依存関係

- 視線推定にUniGaze、ボタン検出にAetherUIを使用するとREADMEに記載。配布ZIPには通常利用に必要なものが含まれると説明されている。

## 実行条件

- README記載の条件は64-bit Windows 10または11とWebカメラ。ソースから実行する場合は64-bit WindowsとPython 3.11が必要で、初回起動時に必要なパッケージをインストールするためオンライン接続が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ReleasesからTabunKoko-win64.zipを取得して展開し、Start.cmdを起動する。Calibrateを一度押し、約55秒のドット追跡を行ってReady表示を確認する。操作時は対象を見てRight Altを押し、表示された文字キーを押す。

## 変更履歴

- 2026-12-25: 初回登録
