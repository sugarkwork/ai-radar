---
name: "Tambora"
genre: "other"
url: "https://github.com/ZDisket/Tambora"
repo: "ZDisket/Tambora"
license: "GPL-3.0"
language: "Python"
flags: ["unverified"]
risk_notes: "READMEではversion 0.1で変更や不具合があり得ると説明されています。AMD・Intel GPUは対応対象として記載されていますが、テスト済みなのはNVIDIA GPUのみです。README記載の性能値は作者側の測定報告で、独立実測ではありません。"
stars: 223
forks: 16
open_issues: 6
size_kb: 47876
created: "2026-12-28"
updated: "2026-12-29"
archived: false
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Machinedelusion/status/2138397970852724963"]
fetched_at: "2026-12-31T10:18:50.523447+00:00"
---

# Tambora

## 出来ること

- Blender用のレンダーエンジン。READMEによると、少数のレイを使い、近傍ピクセル間で光の情報を共有し、初回バウンス後は既に得られた光の情報を参照してレンダリングします。残るノイズはAIデノイザーで処理します。Cyclesのマテリアルとライトを利用できるとREADMEに記載されています。

## 目的・背景

- READMEは、ゲームのレイトレーシングのようにピクセル間で光を再利用し、Cyclesより少ないレイで描画することを狙いとして説明しています。近似による画質上の代償があり、Cyclesのほうが長時間の計算で物理的に正確な結果に近づく、とREADMEに記載されています。

## 依存関係

- README記載の導入条件はBlender 5.3、レイトレーシング対応GPU、最新のGPUドライバーです。CUDAやOptiXは不要とされています。レイトレーシング非対応の旧型GPU向けにはRaster品質設定の説明があります。

## 実行条件

- READMEではWindows 10/11またはUbuntu 24.04以降を対象としています。NVIDIA、AMD、Intelの対応GPU系列が列挙されていますが、テスト済みなのはNVIDIA GPUのみと明記されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesからWindowsまたはLinux用ZIPをダウンロードする。READMEでは展開しないよう案内しています。
2. BlenderのEdit > Preferences > Get Extensionsを開き、右上のメニューからInstall from Diskを選んでZIPを指定する。
3. Render PropertiesでRender EngineをTamboraに設定する。静止画はF12、ビューポートはRendered表示で確認できます。

## 変更履歴

- 2026-12-31: 初回登録
