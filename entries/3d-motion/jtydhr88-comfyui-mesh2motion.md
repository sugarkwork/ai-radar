---
name: "ComfyUI-mesh2motion"
genre: "3d-motion"
url: "https://github.com/jtydhr88/ComfyUI-mesh2motion"
repo: "jtydhr88/ComfyUI-mesh2motion"
license: "unknown"
stars: 261
language: "HTML"
created: "2025-12-04"
updated: "2026-05-08"
forks: 25
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 59873
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/CY160909/status/2127262467176739139"]
fetched_at: "2026-12-01T00:35:16.693127+00:00"
---

# ComfyUI-mesh2motion

## 出来ること

- ComfyUIの「Mesh2Motion Explore」カスタムノード内で、リグ、アニメーション、カメラプリセットを選んで3Dシーンを編集できます。カメラ移動を調整し、現在の再生位置のIMAGEと、カメラ移動全体をレンダリングしたVIDEOを出力します。READMEではカメラプリセット116種、8カテゴリと説明されています。

## 目的・背景

- Mesh2Motionを大幅に変更したComfyUI向けプラグインです。編集状態をnode.propertiesに保存し、ワークフロー再読み込み時に復元することや、VIDEO出力をノードから直接得ることをREADMEで説明しています。

## 依存関係

- READMEによると追加のPython依存関係はなく、その他の要素は同梱またはComfyUIに含まれます。動画処理にはPyAVによるサーバー側デコードを使用すると記載されています。

## 実行条件

- ComfyUIのcustom_nodesへリポジトリをクローンしてComfyUIを再起動します。ブラウザーでの動画記録はWebCodecs VideoEncoderを既定で使い、利用できない環境ではMediaRecorderへフォールバックするとREADMEに記載されています。READMEはSafari 17未満、古いFirefox、LAN IPのHTTPなどをフォールバック例として挙げ、HTTPSまたはlocalhostを対処例としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、ComfyUI/custom_nodesで `git clone https://github.com/jtydhr88/ComfyUI-mesh2motion.git` を実行し、ComfyUIを再起動することです。ワークフローに「Mesh2Motion Explore」ノードを追加し、エディターでリグ・アニメーション・カメラプリセットを選び、width・height・fpsを設定してQueue Promptを実行します。

## 変更履歴

- 2026-12-04: 初回登録
