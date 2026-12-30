---
name: "電子部品 3Dライブラリ"
genre: "link-asset"
url: "https://github.com/sin1n24/electronic-parts-3d"
repo: "sin1n24/electronic-parts-3d"
license: "unknown"
stars: 206
language: "HTML"
created: "2026-12-27"
updated: "2026-12-30"
forks: 10
open_issues: 0
commits_30d: 31
commit_cadence: "daily"
commits_90d: 31
size_kb: 385481
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、ほとんどの部品モデルは実物との照合・測定が未完了とされている。基板・ケース・治具の設計前に、使用する部品の実寸確認が必要。フォルダごとにライセンスが異なるため、利用対象の条件を確認すること。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2137987015782113791"]
fetched_at: "2026-12-30T20:43:57.910407+00:00"
---

# 電子部品 3Dライブラリ

## 出来ること

- 電子部品・基板など514種の3Dデータを配布。README記載の内訳は、公開データシート等から作成した部品252種、M5Stack 64種、Adafruit 70種、Waveshare 20種、Espressif 35種、Arduino 30種、KiCad公式ライブラリ由来33種、LILYGO 2種、SO-ARM100由来1種、作者の基板・キット7種。データ形式は対象ごとに異なり、READMEではSTEP、STL、色付き3MFが案内されている。カタログHTMLをダウンロードしてブラウザで開くと、画像・寸法・注意・出典を確認できる。

## 目的・背景

- 秋月電子通商で購入できる部品を中心に、公開データシートやカタログの寸法をもとにした形状モデルを集約。作者は非公式の個人制作物と説明しており、各販売元・メーカーとは無関係。

## 依存関係

- READMEに、利用に必要なソフトウェア依存関係の記載は確認できない。

## 実行条件

- 個別のSTEP・STL・3MFファイルは対応する3Dソフトで利用する。カタログ.htmlはダウンロード後にブラウザで開く。READMEにBlenderの対応版や動作条件の記載は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 配布される3D素材の基本条件は CC BY 4.0（版1.18.1、README記載日2026-12-30）。ただし全素材一律ではなく、M5Stack・AdafruitはMIT、WaveshareはApache-2.0、Espressif・Arduino・KiCadはKiCad例外付きCC BY-SA 4.0、LILYGOはMIT、SO-ARM100はApache-2.0とREADMEに記載。個別フォルダや素材の追加条件があり得るため、利用対象の同梱ライセンスも確認が必要。確認日時: 2026-12-31 JST。（出典: https://github.com/sin1n24/electronic-parts-3d）
商用利用: 作者制作物についてはクレジット表記を条件に商用利用可とREADMEに記載。Espressif・Arduino・KiCad由来データはCC BY-SA 4.0系の条件で、形状を変更して配布する場合は同ライセンスでの公開が必要と説明。素材自体の再配布条件は各フォルダの適用ライセンスを確認すること。（出典: https://github.com/sin1n24/electronic-parts-3d）
クレジット表記: 作者制作物はクレジット表記が条件。KiCad由来データは自分の基板・機器の設計に使うだけなら出どころ表示不要とREADMEに記載。その他の収録物は各ライセンス条件を確認。（出典: https://github.com/sin1n24/electronic-parts-3d）
対応ファイル形式: README記載では、データシート由来の部品はSTEP・STL・3MF。M5StackはSTL・色付き3MF。Adafruit・WaveshareはSTL・色付き3MFで、STEPは公式へのリンク。Espressif・Arduinoの公式STEP由来データは変換物。（出典: https://github.com/sin1n24/electronic-parts-3d）

## 最短手順

- GitHubの「Code」から「Download ZIP」で一括取得する。個別利用では対象のSTEP/、STL/、3MF/内のファイルを選んでダウンロードする。部品寸法を設計に使う前に、実物を測定して確認する。

## 変更履歴

- 2026-12-30: 初回登録
