---
name: "humanoid-clips"
genre: "3d-motion"
url: "https://github.com/IAFahim/humanoid-clips"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿抜粋はTポーズを除いて84クリップと述べるが、READMEはUAL1_Standard.fbxとUAL2_Standard.fbxの合計86クリップを記載。数え方または版の違いは確認できない。 投稿抜粋はTポーズを除き84クリップと述べる一方、READMEはUAL1_Standard.fbxとUAL2_Standard.fbxの合計86クリップと記載。数え方や版の違いはREADMEだけでは確定できない。README記載のリターゲット検証結果は作者側の報告であり、独立した再現確認ではない。 GitHub APIでライセンスを確認できていません。"
repo: "IAFahim/humanoid-clips"
stars: 22
forks: 1
open_issues: 1
size_kb: 9758
language: "Python"
created: "2026-12-04"
updated: "2026-12-19"
archived: false
license: "unknown"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135374803251179885"]
fetched_at: "2026-12-23T05:01:38.584680+00:00"
---

# humanoid-clips

## 出来ること

- 公式READMEでは、Humanoidキャラクターで再生できるUnity向けアニメーションクリップ集と説明されている。READMEは86クリップを対象にしたリターゲット検証結果も報告しているが、これはリポジトリ作者側の測定報告。

## 目的・背景

- QuaterniusのクリップとモデルをUnityで利用するためのパッケージ。READMEによると、素材はCC0。

## 依存関係

- READMEの導入手順ではUnity Package Managerを利用する。追加の依存条件はルートREADMEに記載されていない。

## 実行条件

- UnityプロジェクトでPackage ManagerからGit URLを指定して導入する。READMEに記載された検証環境はUnity 7000.0.0a22、NixOS、Vulkanなど。これは作者側の検証環境であり、必要環境の一覧とは限らない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UnityのPackage Managerで「+」→「Install package from git URL」を選び、`https://github.com/IAFahim/humanoid-clips.git?path=/com.humanoid.clips#main` を入力する。

## 変更履歴

- 2026-12-23: 初回登録
