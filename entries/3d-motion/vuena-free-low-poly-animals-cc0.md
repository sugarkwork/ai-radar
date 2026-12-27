---
name: "Free Low-Poly Animals (CC0): rigged cat, fox and owl"
genre: "3d-motion"
url: "https://github.com/Vuena/free-low-poly-animals-cc0"
repo: "Vuena/free-low-poly-animals-cc0"
license: "CC0-1.0"
stars: 2
language: "unknown"
created: "2026-11-12"
updated: "2026-11-26"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 7248
archived: false
flags: ["unverified"]
risk_notes: "作者の説明では、アニメーションはゲームやジオラマ向けのインプレース動作で、モーションキャプチャ品質ではありません。個別環境での読み込みや動作は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2136990450515079572"]
fetched_at: "2026-12-27T13:34:59.079930+00:00"
---

# Free Low-Poly Animals (CC0): rigged cat, fox and owl

## 出来ること

- 猫・キツネ・フクロウのリグ付きモデルをGLBまたはFBXで利用できます。各モデルに12個のアニメーションクリップがあり、フクロウはrunの代わりにfly（インプレースのホバリング）を収録。各ファイルに通常メッシュとモバイル向けLODメッシュが含まれます。README記載の利用方法は、BlenderではGLBを読み込み、Godot 4ではGLBをプロジェクトに追加、UnityではTexturesフォルダーを隣に置いてFBXを読み込む方法です。

## 目的・背景

- 作者は自身のより大きな「Cute Pets & Wildlife」パックから3体を抜き出した無料サンプルとして説明しています。モデルとテクスチャはAI生成ではなく、作者のBlender Pythonコードで手続き的に制作したとのことです。

## 依存関係

- READMEに外部依存関係の指定はありません。Godot 4の読み込みではGLB、UnityではFBXと隣接するTexturesフォルダーを使う手順が記載されています。

## 実行条件

- README記載の条件は、Godot 4でGLBを追加する方法、UnityでTexturesフォルダーとFBXを読み込む方法、BlenderでGLBを読み込む方法です。Godot 4では読み込みシーンにarmatureと12クリップ入りのAnimationPlayerが含まれるとの説明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: このリポジトリ内の3体の素材にCC0 1.0 Universalを適用。READMEは商用利用を含む利用を可と説明。リンク先のフルパックには別ライセンスが適用される。（出典: https://github.com/Vuena/free-low-poly-animals-cc0）
商用利用: リポジトリ内の素材は商用利用可。READMEは帰属表示不要と説明している。素材ファイル自体の再配布に関する追加条件は引用箇所では明示されていない。（出典: https://github.com/Vuena/free-low-poly-animals-cc0）
クレジット表記: READMEではクレジット不要と説明。（出典: https://github.com/Vuena/free-low-poly-animals-cc0）
対応ファイル形式: 各動物のGLBとFBX、および6枚のPNGテクスチャ（各動物のalbedoとORM）。GLBにはテクスチャが埋め込まれている。Blenderでの読み込み方法としてGLBを記載。（出典: https://github.com/Vuena/free-low-poly-animals-cc0）

## 最短手順

- Blenderではリポジトリ内のGLBフォルダーから対象の.glbを読み込みます。READMEでは、テクスチャはGLBに埋め込まれていると説明されています。

## 変更履歴

- 2026-12-27: 初回登録
