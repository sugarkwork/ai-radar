---
name: "Toyxyz Blender Retargeter"
genre: "3d-motion"
url: "https://github.com/toyxyz/toyxyz-blender-retargeter"
repo: "toyxyz/toyxyz-blender-retargeter"
license: "GPL-3.0"
stars: 92
language: "Python"
created: "2026-11-12"
updated: "2026-11-29"
forks: 6
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 157
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/toyxyz3/status/2120734403605500312"]
fetched_at: "2026-12-05T13:20:17.665743+00:00"
---

# Toyxyz Blender Retargeter

## 出来ること

- READMEによると、体型の異なるリグ間で人型モーションを転送し、ライブプレビュー後にBlender Actionへベイクできます。自動ボーン照合、手動マッピング、JSONプリセット、参照ポーズ・四肢のリーチ・ルート移動・足の接地の調整に対応します。手の接触制御には制限があり、荷重動作で手のひらを接地したままにする機能などは限定的と記載されています。

## 目的・背景

- 異なる体型のキャラクターリグへ自然な人型モーションを移すためのBlenderアドオンです。READMEでは、比率を考慮したルート移動、調整可能な四肢のリーチ、足の接地により、ターゲットリグに合わせて歩幅や足の配置を調整すると説明しています。効果の説明は作者によるもので、独立実測ではありません。

## 依存関係

- READMEに記載なし。

## 実行条件

- README記載の対応環境はBlender 5.0以降です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. アドオンZIPをダウンロードし、Preferences → Get Extensions → Install from Diskからインストールします。
2. 3D ViewportのサイドバーでRetargetタブを開き、SourceとTargetのArmatureを選びます。
3. Bone Mapping → Build Bones Listを実行し、割り当てを確認してConnectをクリックします。
4. モーションをプレビューし、編集可能な結果にするにはBake to Actionをクリックします。

## 変更履歴

- 2026-12-05: 初回登録
