---
name: "UnityGLTF"
genre: "3d-motion"
url: "https://github.com/KhronosGroup/UnityGLTF"
flags: ["unverified"]
risk_notes: "READMEの手順と機能説明に基づく登録です。実際の導入・動作および再現性は独立確認していません。HDRPは機能が限定的で、積極的に保守されていないとREADMEに記載されています。"
repo: "KhronosGroup/UnityGLTF"
stars: 2252
forks: 539
open_issues: 69
size_kb: 212567
language: "C#"
created: "2017-03-09"
updated: "2026-11-27"
archived: false
license: "MIT"
commits_30d: 49
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/dextune/status/2120833996154413159"]
fetched_at: "2026-12-06T20:42:46.690825+00:00"
---

# UnityGLTF

## 出来ること

- Unity上でglTF 2.0アセットをEditorと実行時にインポート・エクスポートできます。READMEには、複数クリップのアニメーション、スキンメッシュ、ブレンドシェイプ、拡張用プラグインやコールバックの対応が記載されています。WebGLを含むUnity対応プラットフォームで動作するとREADMEは説明しています。

## 目的・背景

- glTFのインポート・エクスポートをUnityプロジェクトのパイプラインに合わせて拡張するためのライブラリです。READMEによると、glTFastと同一プロジェクトで共存でき、例としてglTFastでインポートしUnityGLTFでエクスポートする構成が挙げられています。

## 依存関係

- READMEはネイティブ依存がなく、pure C#と説明しています。URPとBuilt-In Render Pipelineを推奨し、HDRPは機能が限定的としています。

## 実行条件

- READMEはUnity 2021.3、2022.3、6000.0以降のLTS版を推奨しています。Unity 2020.3ではUnityGLTF 2.9.1-rc以前の旧版を使うよう記載されています。非LTS版の問題は対応されない可能性が高いとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のGit経由の導入手順: UnityでWindow > Package Managerを開き、+からAdd Package from git URLを選択して、https://github.com/KhronosGroup/UnityGLTF.git を入力しAddを押します。特定バージョンを指定する場合はURL末尾に #release/<タグ> またはコミットを追加します。この手順はREADMEを出典とし、実際の導入・動作は未確認です。

## 変更履歴

- 2026-12-06: 初回登録
