---
name: "babylon-mmd"
genre: "3d-motion"
url: "https://github.com/noname0310/babylon-mmd"
repo: "noname0310/babylon-mmd"
license: "MIT"
stars: 278
language: "TypeScript"
created: "2023-03-24"
updated: "2026-10-28"
forks: 23
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 587162
archived: false
flags: ["unverified"]
risk_notes: "READMEの使用例は掲載された手順の根拠であり、独立した実機検証の結果ではない。利用時の再現性は未確認。PMX 2.1およびセルフシャドウ・グラウンドシャドウ仕様には未対応とREADMEに記載。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130165475816730846"]
fetched_at: "2027-01-02T03:35:42.180613+00:00"
---

# babylon-mmd

## 出来ること

- Babylon.jsでMikuMikuDance（MMD）のPMX/PMDモデルとVMD/VPDモーションを読み込み、アニメーションを実行できる。READMEには物理、IK、モーフ、音声同期、MMD toon shader、再生UI、WebGPU対応が記載されている。実装状況としてWASMベースのスレッド対応Bullet物理とMMD IKも挙げられている。

## 目的・背景

- Babylon.jsでMMDモデルとアニメーションを扱うためのloaderおよびruntime。

## 依存関係

- READMEの使用例はBabylon.jsのEngine、Scene等のAPIとbabylon-mmdのloader/runtimeを使用する。詳細な依存パッケージ一覧は添付READMEに記載なし。

## 実行条件

- TypeScriptのBabylon.jsアプリケーションから利用する例がREADMEにある。WebGL 1.0/2.0およびWebGPUの対応が記載されている。OS、Node.js等のバージョン条件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのTypeScript例では、PMX loaderとruntime animationモジュールをimportし、SceneとMmdRuntimeを作成・登録する。必要に応じてWASM物理runtimeとStreamAudioPlayerを設定し、VmdLoaderでカメラ・モデルのVMDを読み込み、LoadAssetContainerAsyncでPMXを読み込んでモデルruntime animationを作成する。詳細はREADME記載のDocumentationを参照。

## 変更履歴

- 2027-01-02: 初回登録
