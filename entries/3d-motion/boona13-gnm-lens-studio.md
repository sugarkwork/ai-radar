---
name: "GNM Lens Studio"
genre: "3d-motion"
url: "https://github.com/boona13/GNM-Lens-Studio"
flags: ["unverified"]
risk_notes: "作者による性能測定はApple M3 MaxのデスクトップPreviewに限定される。端末性能とSnapchat提出条件は添付READMEの範囲では確認できない。"
repo: "boona13/GNM-Lens-Studio"
stars: 24
forks: 9
open_issues: 0
size_kb: 190881
language: "Python"
created: "2026-12-19"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/tokufxug/status/2134470592095256586"]
fetched_at: "2026-12-21T11:52:25.910474+00:00"
---

# GNM Lens Studio

## 出来ること

- Google GNMの3D頭部を顔に追従させ、ランドマーク、クローム素材、表情による表面変化を表示する。Adaptiveは頭部フィッティングや独自エフェクト向け。Pulseは表情に伴うしわや複数視点からの再構成向け。

## 目的・背景

- Snapの追跡情報とGoogle GLR Head Small v4の予測を使い、JavaScriptで形状・姿勢・表情を推定する。作者によればライブ近似はオフラインの個人別フィットと異なる場合があり、遮蔽や急な動きで精度が低下する。

## 依存関係

- Lens Studioデスクトップ版、Snapの追跡機能、SnapML、同梱のメッシュ・モデル・スクリプトを使用する。配布ZIPの実行にAPIキーや追加モデルの取得は不要とREADMEに記載されている。

## 実行条件

- Lens Studio 5.25.2を使用。AdaptiveはmacOSでのテストが記載されている。顔は一度に1人。スクリプトは顔プロファイルを記録・送信・保存しないと作者は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GNM-Adaptive-v0.1.1.zipを展開する。
2. フォルダー構成を保ち、GNM Adaptive.esprojをLens Studioで開いて初回インポートを待つ。
3. Previewをタップして表示を切り替える。Loggerで「GNM Adaptive | Google GLR tracking」を確認する。
4. Pulseを使う場合はv0.2.0を展開してGNM Pulse.esprojを開き、Smile Person 6またはカメラで表情を試す。

## 変更履歴

- 2026-12-22: 初回登録
