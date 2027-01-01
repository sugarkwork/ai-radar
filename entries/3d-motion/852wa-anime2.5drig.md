---
name: "Anime2.5DRig"
genre: "3d-motion"
url: "https://github.com/852wa/Anime2.5DRig"
repo: "852wa/Anime2.5DRig"
license: "MIT"
stars: 472
language: "JavaScript"
created: "2026-07-04"
updated: "2026-12-25"
forks: 58
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 19780
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・動作条件はプロジェクト作者の説明で、独立した実機検証は未確認。README末尾は入力で途中までのため、記載されていない依存関係や実行条件の詳細は不明。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137905475316551994"]
fetched_at: "2026-12-31T23:59:55.341176+00:00"
---

# Anime2.5DRig

## 出来ること

- パーツ分けPSDをブラウザに読み込ませ、自動リギングして2.5Dアバターとして動かすツール。READMEではアイドルモーション、まばたき、母音ごとの口パク、髪の物理、表情プリセット、カメラ・マイク入力、PNG・動画書き出し、OBS連携を説明している。PSDレイヤーの自動認識やアンカー編集にも対応すると作者が記載。

## 目的・背景

- 従来手作業としていたメッシュ分割・変形・物理設定を自動化し、パーツ分けPSDから動く2.5Dアバターを作ることを目的としている（READMEの作者説明）。

## 依存関係

- READMEで明示されているものは、ブラウザ上のWebGL2、顔追跡用の同梱MediaPipe FaceMesh、OBS連携用のPython 3。古いブラウザでWebAssembly SIMDが使えない場合は同梱版と同じ版をCDNから取得すると記載。その他の依存関係はREADME抜粋から確認できない。

## 実行条件

- READMEではGitHub Pagesで公開する方法、またはローカルで `python obs_server.py` を起動する方法を案内し、`python -m http.server 8000` でも動作すると記載。カメラ追従とマイク口パクはHTTPSまたはlocalhostが必要。`file://` からの直接起動でもPSDのドロップ再生は可能との説明。OBS連携にはPython 3が必要。対応OSや詳細なブラウザ要件はREADME抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの案内に従いGitHub Pagesで公開するか、ローカルで `python obs_server.py`（または `python -m http.server 8000`）を起動する。
2. ページを開き、パーツ分けPSDをドロップするか、サンプルを読み込む。
3. 自動リグ後、アイドルモーション・まばたき・口パク・髪物理が適用される。必要に応じてレイヤー、アンカー、動作設定を調整し保存する。

OBS透過出力は `start_obs.bat` でローカルサーバーを起動し、編集画面を開いた後、OBSのブラウザソースにREADME記載のURLを設定する。入力抜粋ではURLの一部が伏せられている。

## 変更履歴

- 2027-01-01: 初回登録
