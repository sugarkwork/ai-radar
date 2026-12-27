---
name: "Diorama Studio"
genre: "3d-motion"
url: "https://github.com/filipesp/diorama-studio"
repo: "filipesp/diorama-studio"
license: "GPL-3.0"
stars: 12
language: "Python"
created: "2026-12-09"
updated: "2026-12-09"
forks: 3
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 28350
archived: false
flags: ["unverified"]
risk_notes: "機能・性能の記述はREADMEにある作者の説明です。実機での動作、レンダー時間、GPU破損フレームの判定・再レンダー、キャンセル後の再開は独立確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131199792353329429"]
fetched_at: "2026-12-27T21:30:11.735926+00:00"
---

# Diorama Studio

## 出来ること

- Blenderで、砂漠・森林・雪・火山を巡るループ地形、戦闘機、天候、昼夜変化、合成音楽・効果音を含むアイソメトリックなジオラマを生成するアドオンです。Low poly、Pixel art、Neonのスタイルを選べます。READMEによるとPixel artとNeonはコンポジターで処理され、ビューポートではなくレンダーに表示されます。動画のセーフレンダーは別のBlenderプロセスで実行し、PNGフレーム保存、キャンセル後の再開、黒またはGPU破損と判定したフレームの再レンダー、MP4への音声合成に対応すると作者は説明しています。

## 目的・背景

- ワンクリックでアニメーション付きのアイソメトリックなジオラマを作成し、シームレスにループする動画としてレンダーすることを目的としたBlenderアドオンです。機能と目的の説明はリポジトリREADMEに基づきます。

## 依存関係

- READMEには、音声生成にnumpyを使用し、外部音声ファイルは不要とあります。その他の依存関係はREADMEに記載がありません。

## 実行条件

- README記載の要件はBlender 5.x（5.3でテスト済み）、EEVEEです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesまたは`release/`フォルダーから`diorama_studio_v8_2.zip`を取得します。
2. BlenderのEdit > Preferences > Add-ons > Install from DiskでZIPを選択し、アドオンを有効にします。展開しないでインストールする手順がREADMEに記載されています。
3. 3Dビューポートのサイドバー（N）からDioramaタブを開き、Duration、Speed、Mountain height、Seed、Quality、Styleを設定します。
4. 必要なbiomesとeffectsを選び、Generate new sceneをクリックします。動画はRender video (direct)またはRender video (safe)でレンダーできます。

## 変更履歴

- 2026-12-27: 初回登録
