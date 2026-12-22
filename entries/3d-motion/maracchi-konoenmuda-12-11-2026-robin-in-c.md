---
name: "Robin in C (Universal)"
genre: "3d-motion"
url: "https://github.com/maracchi-konoenmuda/12-11-2026-Robin-in-C"
repo: "maracchi-konoenmuda/12-11-2026-Robin-in-C"
license: "Apache-2.0"
stars: 80
language: "C"
created: "2026-12-11"
updated: "2026-12-13"
forks: 11
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 58065
archived: false
flags: ["unverified"]
risk_notes: "Apache-2.0の対象はREADME記載のオリジナルソースコードです。web/assets/のモデル・アニメーション・画像等はHoYoverse等の権利物で、Apache-2.0の対象外。READMEは非商用のファン交流・学習・技術研究用途と記載しています。実機での動作や性能主張は独立確認していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135193611453309375"]
fetched_at: "2026-12-22T08:35:33.751160+00:00"
---

# Robin in C (Universal)

## 出来ること

- READMEは、純C11で実装したリアルタイム3Dキャラクター駆動・描画を説明しています。アニメーション機能として、脚の2-Bone IKによる接地、髪・リボン・スカートのばね物理、カメラ注視、自動まばたき、14種の表情、母音口形テストを挙げています。WebAssemblyとWebGL2のブラウザ版があり、README記載の対象はWindows、macOS、Linux、iOS、Android、HarmonyOSです。これらの機能・対応範囲と性能に関する記述はREADMEによるもので、独立した実機検証はしていません。

## 目的・背景

- ゲームエンジンに依存せず、共通のC11コアと複数の描画バックエンドで3Dキャラクターを動作・描画するプロジェクトとしてREADMEに説明されています。

## 依存関係

- READMEのネイティブ版ビルド手順はCMakeとSDL2を使用します。WindowsではSDL2を静的に取得・リンクすると記載されています。WebAssembly版のローカルビルドにはEmscripten（emcc）が必要です。

## 実行条件

- ブラウザ版はREADME記載のGitHub Pagesデモから利用できます。ネイティブ版はWindows、macOS、Linux向けの手順があり、WebAssembly版はビルド後に静的サーバーでweb/ディレクトリを配信する手順です。READMEのプラットフォーム表では、Android/HarmonyOS 2–4はARM64・OpenGL ES 3.0、iOS/HarmonyOS NEXT (5+)はARM64・WebGL2とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザではREADME掲載のGitHub Pagesデモを開きます。ネイティブ版はリポジトリのルートで `cmake -S native -B build -DCMAKE_BUILD_TYPE=Release`、`cmake --build build --config Release` を実行し、README例に従って `./build/robin_live --pack web/assets/robin.pack --size 1280x720 --quality auto` を起動します。WebAssembly版はEmscriptenを用意して `sh web/build_web.sh` を実行し、その後 `python -m http.server 8080 --directory web` でプレビューします。

## 変更履歴

- 2026-12-22: 初回登録
