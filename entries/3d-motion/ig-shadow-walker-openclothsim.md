---
name: "Open Cloth Sim"
genre: "3d-motion"
url: "https://github.com/ig-shadow-walker/openClothSim"
repo: "ig-shadow-walker/openClothSim"
license: "Apache-2.0"
stars: 25
language: "C#"
created: "2026-12-22"
updated: "2026-12-22"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 23019
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135691914405937289"]
fetched_at: "2026-12-23T19:34:55.983558+00:00"
---

# Open Cloth Sim

## 出来ること

- リグにスキニングされた衣服を対象に、制御点を用いて布の動きを計算し、身体や手との接触を扱うとREADMEは説明しています。衣服の全三角形を直接シミュレーションせず、最大640個のハンドルで動かす設計です。README記載の制約として、静的メッシュは対象外、衣服同士のゆるい部分や衣服自身との衝突には対応せず、衣服のモーフターゲットは実行中に読み込まれません。

## 目的・背景

- READMEによると、Zetta 3D内でキャラクター衣服を動かすために開発され、独立ライブラリとして公開されました。READMEはZettaアカウント不要で任意のスキニング済みキャラクターに利用できるとしています。

## 依存関係

- three.js版はthree.js 0.150以降、Unity版はUnity 2022.3以降、Unreal Engine版はUnreal 5が必要とREADMEに記載されています。Unityは6000.6、Unrealは5.8でのみテストしたとの記載があります。

## 実行条件

- three.js版はCPU上のメインスレッドで動作するとREADMEにあります。three.jsパッケージはnpm未公開で、リポジトリからビルドする必要があります。Unity版・Unreal版はそれぞれのエンジンプロジェクトに導入します。README記載のベンチマークはApple M4 Pro上での測定で、他環境での性能は示していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UnityではPackage Managerから「+ > Install package from git URL」を選び、`https://github.com/ig-shadow-walker/openClothSim.git?path=/unity` を入力します。導入後、キャラクターに「Physics > Open Cloth」を追加して衣服を指定します。Unreal Engineでは `unreal/OpenClothSim` をプロジェクトの `Plugins` フォルダへコピーし、キャラクターに「Open Cloth」コンポーネントを追加して衣服を指定します。three.jsでは `cd threejs && npm install && npm run demo` でデモを試せます。これらは公式README掲載の手順で、ここでは独立した実行確認をしていません。

## 変更履歴

- 2026-12-23: 初回登録
