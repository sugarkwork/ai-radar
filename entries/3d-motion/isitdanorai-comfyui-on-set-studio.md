---
name: "On-Set Studio"
genre: "3d-motion"
url: "https://github.com/IsItDanOrAi/ComfyUI-On-Set-Studio"
repo: "IsItDanOrAi/ComfyUI-On-Set-Studio"
license: "unknown"
stars: 16
language: "Python"
created: "2026-08-01"
updated: "2026-12-08"
forks: 3
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 3826
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub API上でunknown。READMEに利用条件の記載が確認できないため、利用許諾は不明。入力されたREADME本文は途中で終わっており、依存関係や実行条件の詳細は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mapte_fireball/status/2135704440737050789"]
fetched_at: "2026-12-24T05:01:13.815234+00:00"
---

# On-Set Studio

## 出来ること

- READMEによると、FBX / OBJ / GLBオブジェクトの読み込みと基本3D形状の作成、Mixamoリグのキャラクター操作、FK/IKによるポーズ編集、キーフレームアニメーション、カメラと照明の設定ができる。ComfyUIへ各種パスやJSON構造を送信する機能も記載されている。ARDY連携によるテキストからのモーション生成は任意の機能として紹介されている。これらはREADMEに記載された機能で、独立した動作確認はしていない。

## 目的・背景

- READMEでは、文章プロンプトだけに頼らず、シーンのブロッキング、照明、レンズ、カメラ移動を先に組み立て、その情報をComfyUIへ渡すためのツールとして説明している。

## 依存関係

- READMEではComfyUIのカスタムノードとして動作すると説明している。ARDYは別のローカルサービスとして任意利用。実写映像処理に使う外部ツールも任意とされているが、入力されたREADME本文では具体的な依存関係を確認できない。

## 実行条件

- READMEではブラウザベースのツールと説明している。ARDY利用時はモデル読み込み中に約14 GBのVRAMが必要との記述がある。これはREADME記載の目安であり、独立計測ではない。その他のOS・ハードウェア・バージョン要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 入力されたREADME本文には、導入から実行までの具体的な手順を確認できない。

## 変更履歴

- 2026-12-24: 初回登録
