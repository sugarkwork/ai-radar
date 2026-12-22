---
name: "PSD2Live"
genre: "other"
url: "https://github.com/tsunehimatoi/psd2live"
repo: "tsunehimatoi/psd2live"
license: "GPL-3.0"
stars: 1403
language: "Kotlin"
created: "2026-09-03"
updated: "2026-12-21"
forks: 144
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 205067
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「1400 Star」は取得済み計測値（1403）と一致します。README記載の自動セットアップやランタイム機能について、実用性・再現性は独立確認していません。Cubism形式の利用には公式SDK等の別途条件があり、READMEではSDKを配布しないとしています。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Maxdkhye/status/2135030794062344281"]
fetched_at: "2026-12-21T20:26:05.682381+00:00"
---

# PSD2Live

## 出来ること

- 公式READMEは、分層PSDや単画像、SVGから始める2Dバインド・アニメーション編集、適応メッシュ生成、表情・動作の編集、物理シミュレーションを説明しています。CLI/MCP経由の無頭エンジン利用、分岐履歴、`.p2lrt`ランタイムやCubism形式などへの書き出しも記載されています。これらはREADMEにある機能説明であり、独立した動作確認結果ではありません。

## 目的・背景

- READMEは、クリエイター向けのデスクトップ制作、Agentによる自動化、アプリやゲームエンジンへのランタイム組み込みを用途として挙げています。画像生成モデルや建模Skillは内蔵せず、AIによる生成後も手作業での調整が必要となる場合があると説明しています。

## 依存関係

- READMEによると、`p2l-runtime`は既定ビルドで第三者SDKへの依存がなく、Cubism Coreとの互換機能は任意で有効化する構成です。公式Cubism SDKはリポジトリや配布物に含まれず、利用者が別途取得する必要があるとされています。

## 実行条件

- READMEはWindows、macOS、Linux向けのデスクトップ版、独立した無頭パッケージまたはクロスプラットフォームFat JARを案内しています。対応OSごとの具体的なバージョン要件や必要ハードウェアは、提供されたREADME本文から確認できません。

対応言語: 自動セットアップ機能は、中国語・英語・日本語・韓国語のPSDレイヤー名を認識するとREADMEに記載されています。これはレイヤー名認識の範囲であり、アプリ全体や他の生成機能の対応言語を示すものではありません。（出典: https://github.com/tsunehimatoi/psd2live）
日本語対応: 日本語は、PSDレイヤー名の自動認識対象として記載されています。その他の機能で日本語を入力・出力できるかは、提供されたREADME本文から確認できません。（出典: https://github.com/tsunehimatoi/psd2live）

## 最短手順

- READMEに記載された制作の流れは、分層PSDを読み込み、軽量な自動起手で基本フレームを作り、編集・精修した後に目的の形式へ書き出すものです。無頭利用ではCLIの`help`、`server`、`call`やMCP接続が案内されています。投稿にあるAI生成立ち絵からゲームエンジンへ持ち込む一連の流れは投稿者の提案であり、READMEに同一手順の再現結果は示されていません。

## 変更履歴

- 2026-12-22: 初回登録
