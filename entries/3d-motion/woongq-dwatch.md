---
name: "DWatch"
genre: "3d-motion"
url: "https://github.com/WoongQ/DWatch"
flags: ["unverified"]
risk_notes: "正式なライセンスファイルはなく、利用・改変条件はREADMEの「Use and adapt as you like」という記述のみ。 GitHub APIでライセンスを確認できていません。"
repo: "WoongQ/DWatch"
stars: 0
forks: 0
open_issues: 0
size_kb: 13
language: "JavaScript"
created: "2026-03-15"
updated: "2026-03-15"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135273381742473474"]
fetched_at: "2026-12-22T23:12:55.398238+00:00"
---

# DWatch

## 出来ること

- ブラウザで3D機械式時計を表示し、マウスで回転できる。実時間とデモ時間を切り替え、Show Movementで文字盤を半透明にして歯車、テンプ、ひげゼンマイなどのムーブメントを表示する。これらは公式READMEの機能説明。

## 目的・背景

- 高級パイロットウォッチ（IWC Mark XVIII / Big Pilotなど）に着想を得た、機械式時計の3Dビューアとして説明されている。

## 依存関係

- Three.js r160、OrbitControls、素のHTML/CSS/JavaScriptを使用。フォントにGoogle FontsのCinzelを使用するとREADMEに記載されている。

## 実行条件

- ビルド手順は不要。プロジェクトルートをHTTPで配信してブラウザで開く手順がREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトルートで `python3 -m http.server 8080` を実行し、ブラウザでローカルサーバーを開く。READMEでは実時間表示が既定で、チェックボックスからムーブメント表示とデモ時間を切り替えると説明されている。

## 変更履歴

- 2026-12-22: 初回登録
