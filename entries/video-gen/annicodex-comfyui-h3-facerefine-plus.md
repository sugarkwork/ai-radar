---
name: "ComfyUI-H3-FaceRefine-Plus"
genre: "video-gen"
url: "https://github.com/AnniCodex/ComfyUI-H3-FaceRefine-Plus"
repo: "AnniCodex/ComfyUI-H3-FaceRefine-Plus"
license: "MIT"
stars: 54
language: "Python"
created: "2026-11-11"
updated: "2026-11-18"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 167130
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・画質・安定性の測定値は作者による報告で、独立した再現確認はしていない。特定の素材・設定・RTX 5090等の条件に基づく結果であり、他の環境での効果は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mapte_fireball/status/2123323657229680696"]
fetched_at: "2026-12-24T23:14:01.883707+00:00"
---

# ComfyUI-H3-FaceRefine-Plus

## 出来ること

- ComfyUI-H3-FaceRefineに追加ノードを加え、顔のちらつき抑制、顔のスティッチ、クロップのアップスケール、色調整、リファイン強度の設定、V1/V2モード選択などを行う。READMEには、V1はフレーム全体のアップスケールと顔の再描画等を組み合わせ、V2はSAM3マスクを使って顔または顔と髪を再描画すると記載。これらの機能説明と比較値は作者の記述。

## 目的・背景

- READMEは、リファイン後の顔の特徴がフレームごとにずれ、元の髪や頭部に対して顔が動いて見える現象を説明し、Flow Lockで特徴位置を補正する設計を紹介している。作者は比較動画と測定値も掲載しているが、独立検証ではない。

## 依存関係

- ComfyUI-H3-FaceRefineが必要。READMEはopencv-pythonを依存として挙げ、ComfyUIに通常含まれると説明。V2にはSAM3ノードと指定モデル・検出器が必要で、VOSR2モードを使う場合はComfyUI-VOSR2も必要と記載。

## 実行条件

- README記載の導入手順は、ComfyUI/custom_nodesで対象リポジトリをgit cloneし、ComfyUIを再起動する方法。V2やVOSR2の追加条件は依存関係を参照。READMEの比較値はRTX 5090など特定条件での作者報告で、他環境での実行・効果は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesで `git clone https://github.com/AnniCodex/ComfyUI-H3-FaceRefine-Plus` を実行し、ComfyUIを再起動する。ノードは「MiniMax H3 / Face Refine」に表示されるとREADMEに記載。既存のComfyUI-H3-FaceRefineも必要。

## 変更履歴

- 2026-12-24: 初回登録
