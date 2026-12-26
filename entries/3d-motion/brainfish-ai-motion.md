---
name: "Motion SDK"
genre: "3d-motion"
url: "https://github.com/brainfish-ai/motion"
repo: "brainfish-ai/motion"
license: "Apache-2.0"
stars: 32
language: "Rust"
created: "2026-11-30"
updated: "2026-12-24"
forks: 5
open_issues: 17
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 230202
archived: false
flags: ["unverified"]
risk_notes: "READMEはMotion SDKがベータ版と記載しています。リポジトリAPIのライセンス表示はApache-2.0、READMEのnpmパッケージ用バッジはMIT OR Apache-2.0です。適用範囲が異なるため、利用時は対象パッケージとリポジトリのライセンスを個別に確認してください。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132611595574432117"]
fetched_at: "2026-12-26T12:49:45.897490+00:00"
---

# Motion SDK

## 出来ること

- RustとWebGPUを使った3Dエンジンです。TypeScriptの型付きシーン定義から、ブラウザ上のWebGPU（WebGL2フォールバック）、ネイティブ、またはヘッドレスで描画できます。READMEにはMP4・GIF・PNGへの出力、アニメーション、マテリアル、ライト、カメラ、物理演算のデモが記載されています。

## 目的・背景

- READMEでは、エージェントがレンダラーのコードではなく型付きTypeScriptのシーンを作成する設計を説明しています。型チェックとバリデーターでシーンの誤りを検出し、同じレンダラーで表示・出力する構成です。

## 依存関係

- ブラウザプレイヤーとTypeScript SDKの利用にはNode.js環境で `npm install @motion-sdk/core @motion-sdk/scene` を実行します。ヘッドレス出力とバリデーターには `cargo install --locked --path crates/motion-sdk-cli` が記載されています。リポジトリ自体をビルドする場合は `npm install` と `npm run build:wasm` が案内され、初回に固定バージョンのツールを取得するとREADMEにあります。

## 実行条件

- READMEはSDKをベータ版としています。ブラウザではWebGPUを使い、WebGL2へフォールバックします。テキスト用フォントは既定で `/fonts/` から読み込むため、READMEはフォントファイルの配置または `fontBase` の設定を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install @motion-sdk/core @motion-sdk/scene` でSDKを導入します。
2. `@motion-sdk/scene` の `defineScene` を使い、シーンをTypeScriptファイルに定義して `export default scene` として公開します。
3. 例のように `node examples/ts/hello-orb.ts > hello-orb.json` でJSONを生成します。
4. `motion-sdk validate hello-orb.json --final` で検証し、`motion-sdk render hello-orb.json --export x_square` で出力します。CLIが必要な場合はREADME記載のCargoコマンドで導入します。

## 変更履歴

- 2026-12-26: 初回登録
