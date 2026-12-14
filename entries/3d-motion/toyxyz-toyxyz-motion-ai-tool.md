---
name: "Toyxyz Motion AI Tool"
genre: "3d-motion"
url: "https://github.com/toyxyz/toyxyz-motion-ai-tool"
repo: "toyxyz/toyxyz-motion-ai-tool"
license: "GPL-3.0"
language: "Python"
created: "2026-11-12"
updated: "2026-11-14"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 16
size_kb: 46699
archived: false
flags: ["unverified"]
risk_notes: "手順と機能説明は公式READMEに基づく。こちらでは実機での動作・再現性を確認していない。"
stars: 63
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/toyxyz3/status/2121559962572976465"]
fetched_at: "2026-12-14T20:40:54.845677+00:00"
---

# Toyxyz Motion AI Tool

## 出来ること

- BlenderでSOMAキャラクターのモーションを生成・編集し、完成したアニメーションをFBXとして書き出せる。公式READMEはKimodo、ARDY、MotionBricksを使用し、モーションブロック、ポーズキー、パス、コントロールレイヤーで編集すると説明している。Windows Companionがモデルをローカルで実行する。

## 目的・背景

- Blender内でモーションを作成・プレビューし、対象キャラクターに合わせたアニメーションを編集するためのツール。投稿者は、別のリターゲティングアドオンと組み合わせると対象キャラクター上でプレビューできると述べている。

## 依存関係

- Windows Companion、Blender 5.2以降、互換性のあるNVIDIA GPUとドライバーが必要。既定のNF4設定ではHugging Faceトークン不要。ゲート付きBF16ファイルのダウンロードにはMeta LlamaモデルへのアクセスとHugging Face Readトークンが必要。

## 実行条件

- Windows Companion 0.46.4とBlenderアドオン0.46.5の組み合わせがREADMEに記載されている。モデル生成には互換性のあるNVIDIA GPUとドライバーが必要。ストレージ要件や速度測定はREADMEが案内する別資料を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式READMEからBlenderアドオンとWindows Companionをそれぞれのリリースから入手する。
2. Windows Companion ZIPを展開し、`install.cmd`を実行してモーションモデルと、要求された場合はテキストエンコーダーを選択する。
3. Blender 5.2以降で「Edit > Preferences > Add-ons > Install from Disk」からアドオンZIPを選び、有効化する。
4. 3D Viewのサイドバーで「Motion AI」を開き、「Start」を押す。既定のインストール先を使う場合は「External App Folder」を空欄にする。

## 変更履歴

- 2026-12-14: 初回登録
