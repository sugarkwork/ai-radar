---
name: "pi-3d-printing — Pi Roam向けBambu Lab 3Dプリントプラグイン"
genre: "other"
url: "https://github.com/mitsuhiko/pi-3d-printing"
repo: "mitsuhiko/pi-3d-printing"
license: "unknown"
stars: 62
language: "TypeScript"
created: "2026-12-30"
updated: "2026-12-30"
forks: 3
open_issues: 3
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 10554
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとmacOS専用で、全体的に未検証。Bambu Studioは /Applications と ~/Library/Application Support/BambuStudio にあることを想定し、実機利用はH3C 1台のみ。ほかのBambu Labプリンターはコマンドラインでのスライスのみ試行済み。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/hsianghui/status/2138513327257190480"]
fetched_at: "2026-12-31T14:45:40.462504+00:00"
---

# pi-3d-printing — Pi Roam向けBambu Lab 3Dプリントプラグイン

## 出来ること

- Pi Roamセッション内でOpenSCADモデルを共同編集し、全員とエージェントに同期するパラメーターのスライダー、ライブ3D表示、プリセット、モデル上のピン留めメモを利用できる。プロジェクトのプリンターを選んでBambu StudioのCLIでスライスし、時間・レイヤー数・フィラメント別重量とモデルが収まるかを表示する。プリンター設定付き3MFのダウンロードやBambu Studioでのオープンにも対応。Piが所有するプリンターについて、ジョブ状態、進捗、温度、カメラ、フィラメントを表示する。

## 目的・背景

- Pi Roamのセッションで人とエージェントがパラメトリックなOpenSCADモデルを共有し、Bambu Labプリンター向けの造形準備と状態確認を行うプラグイン。

## 依存関係

- Node（Pi Roamが実行）。モデリング用OpenSCAD WebAssemblyビルドはプラグインに同梱。スライスとBambu StudioでのオープンにはBambu Studioが必要。ライブカメラ表示にはffmpegが必要。

## 実行条件

- README記載ではmacOS専用。Bambu Studioを /Applications/BambuStudio.app に置き、設定を ~/Library/Application Support/BambuStudio から読み取る想定。プリンター状態はLAN上のMQTT（8883）から読み取り、READMEはcloud modeではプラグインから印刷制御コマンドを送らず、印刷はBambu Studioで行うとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pi Roamのプロジェクトに3D Modelを追加し、OpenSCADソースを編集する。OpenSCADのCustomizerコメントでパラメーターを宣言すると共有スライダーになる。3D Printersをプロジェクトに追加してプリンターを選択し、モデルをsliceする。複数プレートは数値Plateパラメーターと `echo("pi:plates", "Plate", count, min(Plate, count));` を使う。ソリッド部品の個別100%インフィルには境界ボックスを示す `echo("pi:solid", [xmin, ymin, xmax, ymax]);`、木目マスクには `pi_grain_mask` と `echo("pi:grain");` を使う。これらはREADMEに記載された手順で、実用・再現性は未確認。

## 変更履歴

- 2026-12-31: 初回登録
