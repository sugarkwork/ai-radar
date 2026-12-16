---
name: "jsfxr"
genre: "other"
url: "https://github.com/chr15m/jsfxr"
repo: "chr15m/jsfxr"
license: "Unlicense"
stars: 498
language: "JavaScript"
created: "2015-07-27"
updated: "2026-05-05"
forks: 61
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 564
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "README内のJSON風サウンド定義例でp_base_freqの値が「0.2612<F2>6191208337196」となっており、数値として不正です。 READMEのシリアライズ済み音声データ例には「0.2612<F2>6191208337196」という壊れた数値表記があります。この例はそのまま実行できる状態ではありません。READMEには他のAPI例もありますが、実用性と再現性は未確認です。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/unicodef1wn/status/2132701206975795264"]
fetched_at: "2026-12-16T03:48:21.337523+00:00"
---

# jsfxr

## 出来ること

- 公式READMEによると、JavaScriptで効果音を生成・再生でき、プリセットの利用、音声データからの再生、バッファやWAVデータURIの取得、短縮形式とJSONの相互変換ができます。READMEは、サウンド定義を変異させる低レベルAPIにも触れています。

## 目的・背景

- sfxrをHTML5へ移植したプロジェクトで、READMEではゲーム向けの効果音生成ツールとして説明されています。

## 依存関係

- READMEのNode.js手順はnpmパッケージ「jsfxr」を使います。ブラウザー手順ではsfxr.meからriffwave.jsとsfxr.jsを読み込みます。

## 実行条件

- READMEにはNode.jsでのES Modules・バンドラー利用例とCommonJS利用例、およびブラウザーでスクリプトを読み込む例があります。対応するNode.jsやブラウザーのバージョン要件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsでは「npm i jsfxr」を実行し、ES Modulesなら「import { sfxr } from "jsfxr";」、CommonJSなら「const sfxr = require("jsfxr").sfxr;」で読み込みます。続けて「const sound = sfxr.generate("pickupCoin");」「sfxr.play(sound);」のようにプリセットを生成して再生します。ブラウザーではREADME記載のriffwave.jsとsfxr.jsをページに読み込むと、sfxr名前空間を使えます。

## 変更履歴

- 2026-12-16: 初回登録
