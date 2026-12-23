---
name: "Gemini Neko Live2D & VRChat"
genre: "3d-motion"
url: "https://github.com/iswhater/gemini-neko-live2d"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEはCC BY-NC-SA 4.0を明記。GitHubのライセンス判定はunknown。対象素材の帰属表示、非商用、継承条件に注意。 GitHub APIでライセンスを確認できていません。"
repo: "iswhater/gemini-neko-live2d"
stars: 14
forks: 0
open_issues: 0
size_kb: 110367
language: "C#"
created: "2026-12-11"
updated: "2026-12-11"
archived: false
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2133917705933553882"]
fetched_at: "2026-12-23T10:39:43.761124+00:00"
---

# Gemini Neko Live2D & VRChat

## 出来ること

- READMEによると、MediaPipeによるWebカメラの52次元顔捕捉、8種類の平滑化表情、12組の減衰物理、ワイヤーフレーム表示に対応。Live2D Cubism 5.0モデルをVTube StudioやCubism Editorに読み込める。VRChat向けにはFBXとUnity設定プラグインを提供する。

## 目的・背景

- ZipZipPipeの原画を基に再構築したキャラクターを、ブラウザーでの面捕、Live2D、VRChatで利用するための素材と設定をまとめたリポジトリ。

## 依存関係

- ブラウザー版はWebGL2とMediaPipeを使用。VRChat向け設定はUnity 2022.3.22f1、VRChat Creator Companion、SDK3を前提としている。

## 実行条件

- ブラウザー版はdocs内の起動バッチ、またはPythonのHTTPサーバーで起動する。VRChat用一括パッケージはReleases v1.0.0で案内されている。素材にはCC BY-NC-SA 4.0の条件が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザー版はdocsで「启动Live2D工作台.bat」を起動するか、python -m http.server 8765 を実行する。VRChat版はReleasesのStarlightCatgirl_VRChat_OneClick_AllInOne.unitypackageをVCCで作成した対応Unityプロジェクトにインポートし、VRChat一键配置 → 打开配置面板を選ぶ。

## 変更履歴

- 2026-12-23: 初回登録
