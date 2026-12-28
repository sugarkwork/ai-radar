---
name: "Gemini Catgirl Live2D Studio"
genre: "3d-motion"
url: "https://github.com/hibiki-poi/gemini-catgirl-live2d-studio"
repo: "hibiki-poi/gemini-catgirl-live2d-studio"
license: "unknown"
stars: 1
language: "unknown"
created: "2026-12-24"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 1313
archived: false
flags: ["unverified"]
risk_notes: "READMEにはChrome/Edgeでindex.htmlを直接開く手順と、file://ではカメラ・マイクが制限される場合にpython -m http.serverを使う手順が併記されている。実際の動作、60fps・低CPU使用率、映像・音声がサーバーへ送信されないという記述は独立確認していない。リポジトリのライセンスはAPI上unknownで、READMEバッジはMIT / CC BY-NC-SA 4.0と示すが、READMEの提供範囲にLICENSE本文がなく、コードと素材それぞれの適用条件は確定できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2137579326082277791"]
fetched_at: "2026-12-28T22:29:18.065073+00:00"
---

# Gemini Catgirl Live2D Studio

## 出来ること

- READMEによると、122層の透明RGBA画像を使い、WebGL2で表示するブラウザ向け2Dリグ・スタジオ。表情19種、衣装6種、動作12種、手のポーズ7種を切り替えられると説明している。マウス操作、ローカルMediaPipe FaceLandmarkerによる顔追跡、マイク入力による口パク、PNG画像と造形・動作JSONの出力、OBSでの配信設定を案内。機能・性能はREADME内の作者説明で、独立検証していない。

## 目的・背景

- Geminiコミュニティ向け猫娘の2Dリグとブラウザ演播スタジオとしてREADMEで紹介されている。Cubismエディタなしで利用できると作者は説明している。

## 依存関係

- READMEの再ビルド手順はPython依存関係をrequirements.txtからpipで導入するよう案内し、unzipとpython build_studio_html.pyを使用する。具体的な依存パッケージやバージョンは提示されたREADME部分から確認できない。

## 実行条件

- READMEはChromeまたはEdgeでindex.htmlを開く手順を記載。カメラ・マイク権限がfile://で使えない場合は、展開したディレクトリでpython -m http.server 8080を起動する案内がある。FaceLandmarker、WebGL2、OBS連携などの実動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：Releasesから圧縮ファイルを取得して展開し、ChromeまたはEdgeでindex.htmlを開く。画面上の操作パネルで表情・衣装・ポーズを切り替える。カメラ利用で権限が使えない場合は展開先で `python -m http.server 8080` を実行し、ブラウザーからローカルサーバーへアクセスする。

## 変更履歴

- 2026-12-28: 初回登録
