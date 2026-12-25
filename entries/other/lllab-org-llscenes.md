---
name: "LLScenes"
genre: "other"
url: "https://github.com/lllab-org/llscenes"
repo: "lllab-org/llscenes"
license: "unknown"
stars: 32
language: "unknown"
created: "2026-12-21"
updated: "2026-12-23"
forks: 1
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 12
archived: false
flags: ["unverified"]
risk_notes: "データセットはHugging Faceでアクセス申請が必要です。READMEはLLLab Research License 1.0を示していますが、提供資料では条項の詳細を確認できないため、利用条件の詳細は不明です。品質指標と全2,000シーケンスの人手確認はREADMEにある作者の報告で、独立検証ではありません。物理シミュレーション用の質量、衝突形状、ヒンジ制限は体系的に付与されていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Elliott09469128/status/2135619261754155200"]
fetched_at: "2026-12-24T16:09:06.325772+00:00"
---

# LLScenes

## 出来ること

- 実世界スキャン由来の屋内・屋外シーンをBlenderで開き、メッシュ、マテリアル、照明を編集できます。元のカメラ経路を再生し、同じ視点からRGB、深度、表面法線、オブジェクトIDをレンダリングできます。物理シミュレーションには、質量、衝突形状、ヒンジ制限の設定が別途必要です。

## 目的・背景

- 実世界の複数視点画像から、コーディングエージェントがBlenderのPythonで編集可能なシーンを構築するデータセットです。READMEではScanNet++由来の屋内1,000件、DL3DV由来の屋外1,000件を収録すると説明されています。

## 依存関係

- READMEに実行環境や依存パッケージの要件は記載されていません。

## 実行条件

- Hugging Faceのデータセットページでアクセスを申請し、取得後に`scenes.jsonl`の`path`フィールドからシーンフォルダーを参照します。READMEでは、各フォルダーに`scene.blend`、`model.glb`、`track.json`、`render_540.mp4`があると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: LLLab Research License 1.0。非商用研究向け。別ライセンスの構成物は各条件に従う。（確認日: 2026-12-25、出典: https://github.com/lllab-org/llscenes/blob/main/LICENSE）
商用利用: 素材・改変版・出力の商用利用にはLLLabの事前の書面許可が必要。（確認日: 2026-12-25、出典: https://github.com/lllab-org/llscenes/blob/main/LICENSE）
クレジット表記: 再配布時は著作権表示・規約全文を同梱し、READMEまたはモデルカードにLLLabのクレジットと元プロジェクトへのリンクを掲載。（確認日: 2026-12-25、出典: https://github.com/lllab-org/llscenes/blob/main/LICENSE）
対応ファイル形式: 編集用 .blend、静的 .glb、カメラ情報 .json、動画 .mp4。（確認日: 2026-12-25、出典: https://github.com/lllab-org/llscenes）

## 最短手順

- Hugging Faceでアクセスを申請し、取得後に`scenes.jsonl`の`path`で対象フォルダーを特定します。`scene.blend`をBlenderで開いてカメラ経路を確認し、シーンを編集して同じ視点からレンダリングします。

## 変更履歴

- 2026-12-24: 初回登録
