---
name: "Pandeer-chan Live2D Studio"
genre: "3d-motion"
url: "https://github.com/vonzoxo/pandeer-chan-live2d-studio"
repo: "vonzoxo/pandeer-chan-live2d-studio"
license: "AGPL-3.0"
stars: 11
language: "JavaScript"
created: "2026-12-11"
updated: "2026-12-11"
forks: 1
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 16048
archived: false
flags: ["unverified"]
risk_notes: "READMEは公式資料として確認したが、記載された性能・効果（60–120 FPS、追跡が端末内で完結すること等）は独立検証していない。付属のPandeer-chan-Q素材はコードのAGPL-3.0対象外で、作者の許可なしの商用利用等が禁止されている。配信・公開前に自作または利用許諾済みのキャラクターパックへ置き換える必要がある。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132415306798911607"]
fetched_at: "2026-12-26T17:44:59.289264+00:00"
---

# Pandeer-chan Live2D Studio

## 出来ること

- 公式READMEによると、WebGL2とCanvas2Dを使ったLive2D風キャラクター表示、頭部の2.5Dパララックスや髪のメッシュ変形、12種類の表情、マウス操作、ローカルMediaPipeによる顔トラッキングを備える。OBS向けに背景透過の独立オーバーレイを用意し、Studio画面と同期する。キャラクターはPNGレイヤーとcharacter.jsonを含むフォルダーとして追加でき、READMEは最小4レイヤーから最大25枚のPNGまで対応すると説明している。

## 目的・背景

- Cubism SDKに依存せず、ブラウザー上でキャラクターを動かしてOBSへ表示するスタジオとしてREADMEに記載されている。READMEはWebカメラ映像が端末外へ送信されないと説明しているが、この挙動は独立検証していない。

## 依存関係

- README記載の主要技術はReact 19、TypeScript 5.7、WebGL2、Canvas2D、MediaPipe FaceLandmarkerのWebAssembly版。詳しい依存パッケージ一覧やバージョン条件は、提示されたREADME部分からは確認できない。

## 実行条件

- READMEにはStudioがポート5173、OBS用オーバーレイがポート5174で動く構成とある。開発環境の具体的なOS、ブラウザー、Node.js等のバージョン条件は提示されたREADME部分からは確認できない。コードはAGPL-3.0、同梱のPandeer-chan-Q画像・レイヤー素材はAll Rights Reservedで別扱い。

対応言語: READMEはUI操作とキャラクター台詞のローカライズとして英語、中国語（簡体字）、日本語、韓国語を挙げる。（出典: https://github.com/vonzoxo/pandeer-chan-live2d-studio）
日本語対応: README記載では、UI操作とキャラクター台詞が日本語（ja）に対応。（出典: https://github.com/vonzoxo/pandeer-chan-live2d-studio）

## 最短手順

- READMEの説明では、キャラクターパックのフォルダーをpublic/characters/<ID>/へ置き、character.jsonと透過PNGレイヤーを用意する。StudioとOBSで利用でき、TypeScriptの変更や再ビルドは不要とされる。OBSでは専用オーバーレイをソースとして使う。具体的な起動コマンドは提示されたREADME部分に含まれていない。

## 変更履歴

- 2026-12-26: 初回登録
