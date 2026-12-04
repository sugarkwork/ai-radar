---
name: "XR Animator"
genre: "3d-motion"
url: "https://github.com/ButzYung/SystemAnimatorOnline"
repo: "ButzYung/SystemAnimatorOnline"
license: "unknown"
stars: 2034
language: "JavaScript"
created: "2019-04-08"
updated: "2026-11-22"
forks: 188
open_issues: 117
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 6
size_kb: 589408
archived: false
flags: ["unverified"]
risk_notes: "READMEにはコードが古く、整理されていない箇所があるとの作者の説明があります。ライセンスはGitHub APIでunknownと確認されており、利用・改変条件はREADMEから確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120436366920085817"]
fetched_at: "2026-12-02T05:50:55.215989+00:00"
---

# XR Animator

## 出来ること

- READMEによると、Google MediaPipeを使い、Webカメラまたは画像・動画から3D姿勢を検出して、VRM/MMDアバターを身体の動きで操作します。顔・全身・手のトラッキングを選べ、顔トラッキングではARKit互換の52ブレンドシェイプに対応。モーションの記録とVMD/BVH/glTF形式への書き出し、VMD/FBX/BVH/VRMA形式の読み込み、VMC対応アプリへの連携も記載されています。VMC連携や透過背景など一部機能はElectron版のみです。これらはREADMEに記載された機能であり、独立した実機検証ではありません。

## 目的・背景

- 作者はSystem Animatorを引き継ぎ、VTubingやメタバースなどの用途に向けた、映像・WebカメラベースのAIモーションキャプチャアプリとしてXR Animatorを説明しています。

## 依存関係

- READMEでは姿勢検出にGoogle MediaPipeを使用すると説明されています。デスクトップアプリ版はElectronを使用します。

## 実行条件

- Web版は主要なデスクトップ・スマートフォン向けブラウザーで動作するとREADMEに記載されています。ARモードにはARCore対応端末、Android版Chrome、WebXR APIが必要です。READMEは、低いフレームレートの原因としてノートPCの内蔵GPUが使われる場合を挙げ、専用GPUを選ぶ設定を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Web版はREADME記載のXR Animator Web appリンクを開きます。Windows/Linux/macOSのデスクトップ版はREADME記載のGitHub Releasesから入手できます。AndroidでARを使う場合は、ARCore対応端末でGoogle Play Services for ARとChromeを用意し、Web版を開いてメニューの電話アイコンからARモードを有効にします。

## 変更履歴

- 2026-12-04: 初回登録
