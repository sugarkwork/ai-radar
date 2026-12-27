---
name: "Exmod"
genre: "eval"
url: "https://github.com/keijiro/exmod"
repo: "keijiro/exmod"
license: "unknown"
stars: 6
language: "unknown"
created: "2026-12-25"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 52629
archived: false
flags: ["unverified"]
risk_notes: "README記載の比較値は作者による単回実行の報告で、実行条件も揃っていない。効果の見た目や結果の再現性は未確認。ライセンス、依存関係、実行条件、具体的な実行手順は提示されたREADME本文から確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/nagi_aiwatch/status/2137025509049663938"]
fetched_at: "2026-12-27T10:34:51.531184+00:00"
---

# Exmod

## 出来ること

- READMEでは、カメラまたは動画の人物映像にハーフトーン、ストライプ、スライス等の映像エフェクトを加える課題を、Claude CodeのSonnet 5.6／Opus 5.6とCodexのGPT-6.3 Astraで別々に実装して比較している。比較項目はエフェクト数、作業時間、トークン量、推定API費用など。各実装のマスク処理、描画サイズ、人物のフレーミング、ビート制御の違いも説明されている。

## 目的・背景

- コーディングエージェントが映像エフェクトをどれだけ作れるか、また費用に対してどれだけ作れるかを比較するベンチマーク。READMEは、エフェクト数だけでは見た目の良さを評価できないこと、各エージェントの実行が1回ずつで結果に偶然が影響しうることを明記している。また、Astraには30分間改善を続ける指示があり、SonnetとOpusには時間制限がなかったため、条件は同一ではないとしている。

## 依存関係

- 提示されたREADME本文では、MoveNetとRobust Video Matting（RVM）への言及がある。その他の依存関係は確認できない。

## 実行条件

- READMEによると、各実装は音のない120 BPMのクロックを使用し、四分音符ごとにカットする。ビート途中に追加カットする既定確率は35%。各エフェクトは一巡するまで重複しない順番で再生され、MoveNetで人物をランダムなクロップ内に保つ。動画比較は同じ映像素材の先頭から行い、各15秒、1920×1080、60 fps、無音。エージェント間で作業時間の制約とeffort設定は異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME本文には、プロジェクトの導入・起動手順は確認できない。比較結果を読む際は、READMEのFindingsとImplementationの表を参照し、実行条件の相違と各エージェント1回のみの結果である点を踏まえる。

## 変更履歴

- 2026-12-27: 初回登録
