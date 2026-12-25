---
name: "Shader Gradient"
genre: "3d-motion"
url: "https://github.com/ruucm/shadergradient"
flags: ["unverified"]
risk_notes: "READMEはMITと記載しているが、取得済みGitHub APIのlicenseはunknown。パッケージごとの適用条件は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "ruucm/shadergradient"
stars: 3436
forks: 210
open_issues: 18
size_kb: 91584
language: "TypeScript"
created: "2022-04-16"
updated: "2026-12-25"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2133462551606305155"]
fetched_at: "2026-12-25T07:09:45.529101+00:00"
---

# Shader Gradient

## 出来ること

- Reactで動く3Dグラデーションを描画できる。色、速度、強度、形状、カメラなどを設定でき、URLのクエリから設定を読み込める。Vue 3向けパッケージも案内されている。

## 目的・背景

- Webサイトの背景やインターフェースに動く3Dグラデーションを組み込む用途。v2のReactパッケージは描画を担当し、操作UIは別パッケージに分離されている。

## 依存関係

- React版は @shadergradient/react、@react-three/fiber、three、three-stdlib、camera-controls を使用する。TypeScript用に @types/three を開発依存として導入する手順がある。

## 実行条件

- READMEによるとReact 18または19に対応する。Next.js 15 App RouterではReact 19とR3F 9が必要。threeは0.158.0以上。その他の環境ではReactに対応するR3F 8または9を選ぶ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応バージョンを確認し、npm i @shadergradient/react @react-three/fiber three three-stdlib camera-controls を実行する。TypeScriptでは npm i -D @types/three も実行する。ShaderGradientCanvas の内側に ShaderGradient を配置し、cDistance や cPolarAngle を設定する。

## 変更履歴

- 2026-12-25: 初回登録
