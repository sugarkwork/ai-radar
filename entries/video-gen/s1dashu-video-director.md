---
name: "video-director"
genre: "video-gen"
url: "https://github.com/s1dashu/video-director"
repo: "s1dashu/video-director"
license: "MIT"
stars: 956
language: "Python"
created: "2026-07-31"
updated: "2026-12-31"
forks: 120
open_issues: 2
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 145879
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された8モデルの比較結果は作者による2026年12月の各1回の試行です。README自身も参考値としています。独立した再現確認はありません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/s1dashu/status/2138547013985906743"]
fetched_at: "2026-12-31T21:25:38.310450+00:00"
---

# video-director

## 出来ること

- READMEによると、Claude CodeやCodexなどのAgentに入れて、ソフトウェアの宣伝動画を制作するAgent Skillです。台本、スクリーンショット、照明、カメラ移動、ナレーション、音楽、編集を行うと説明されています。3D界面動画と平面界面動画のほか、AI生成映像を使うアニメーション解説、ストーリーアニメーション、ドラマ映像のガイドも案内されています。

## 目的・背景

- ユーザーのアイデアと判断をもとに、ソフトウェアの機能や製品を紹介する動画を作ることを目的とする、とREADMEは説明しています。

## 依存関係

- READMEでは3D界面動画にBlenderが必要で、独立GPUが望ましいとしています。ナレーションと音楽にはLibTVが最適と記載されています。平面界面動画にはNode.js、Python、Chrome、ffmpegが必要です。AI生成映像を使う3種類の動画にはLibTVアカウントが必要で、費用は利用者自身のアカウント負担と記載されています。

## 実行条件

- README記載の導入コマンドは `npx skills add s1dashu/video-director -g` です。以前の版を導入済みの場合は、旧名 `director` のSkillを削除する手順もREADMEにあります。対応OSや各ツールの必要バージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add s1dashu/video-director -g` で導入します。2. Agentに動画の種類や長さ、紹介したい内容を指示します。READMEの例は、アプリの45秒の3D界面動画をナレーションと音楽付きで作る指示です。3D界面動画の詳細な制作方法はREADMEから `films/3d-ui-film/guide.md` に案内されています。

## 変更履歴

- 2026-12-31: 初回登録
