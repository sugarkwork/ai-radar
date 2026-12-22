---
name: "Maya Scene IO"
genre: "3d-motion"
url: "https://github.com/MenuuTUX/maya-scene-io"
repo: "MenuuTUX/maya-scene-io"
license: "GPL-3.0"
flags: ["unverified"]
risk_notes: "作者による説明に基づく。実用性・再現性は未検証。Nativeでは特殊なノードや材質が部分的にしか読み込めない場合がある。.mbの書き出しにはMayaが必要。"
stars: 64
forks: 8
open_issues: 2
size_kb: 2773
language: "Python"
created: "2026-06-26"
updated: "2026-11-07"
archived: false
commits_30d: 0
commits_90d: 25
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134816124608934270"]
fetched_at: "2026-12-21T08:28:06.578573+00:00"
---

# Maya Scene IO

## 出来ること

- Mayaの.ma/.mbをBlenderに読み込み、メッシュ、UV、バインド姿勢の骨格、スキンウェイト、ブレンドシェイプを移行する。Nativeは材質をPrincipled BSDFに再構築し、PBRテクスチャを接続する。基本的なFK/IKリグも生成できる。Maya側のコントロールリグのロジックは移行されない。.mbの書き出しにはMayaが必要。

## 目的・背景

- Mayaをインストールしていない環境で既存のMayaシーンをBlenderに取り込むための拡張。NativeはPythonでファイルを解析し、Maya bridgeはローカルのmayapyでFBX変換を行う。

## 依存関係

- Blender 4.2以降。Nativeの利用にMayaは不要。Maya bridgeと.mb書き出しには同じコンピューター上のMayaが必要。

## 実行条件

- Windows、macOS、Linux。両エンジンはオフライン対応とREADMEに記載。Nativeはプラグインノードや参照に非対応で、構築履歴のみのメッシュは警告付きで省略する。Autoは原則Nativeを使用し、Mayaがある場合の.mb読み込みではbridgeを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesからmaya_scene_importer-x.y.z.zipを展開せずに取得する。2. BlenderのEdit > Preferences > Get ExtensionsからInstall from Disk...を選び、ZIPを指定してInstall and Enableを実行する。3. File > Import > Maya Sceneで.ma/.mbを選ぶ。EngineをAutoにし、必要ならBuild Control Rig (FK + IK)を有効化する。4. File > Export > Maya Sceneで書き出す。

## 変更履歴

- 2026-12-22: 初回登録
