---
name: "Lobe Icons"
genre: "link-asset"
url: "https://github.com/lobehub/lobe-icons"
repo: "lobehub/lobe-icons"
license: "MIT"
stars: 2842
language: "TypeScript"
created: "2024-01-30"
updated: "2026-12-11"
forks: 307
open_issues: 127
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 100
size_kb: 226924
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのMITライセンスは確認できますが、収録された各ブランドロゴ自体の利用条件はREADMEに記載されていません。ロゴの商用利用や再配布条件は不明です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xclayo/status/2132607885041426920"]
fetched_at: "2026-12-26T17:58:04.824073+00:00"
---

# Lobe Icons

## 出来ること

- AIモデル、プロバイダー、アプリのロゴをまとめたアイコンセットです。READMEはReact、React Native、静的SVG・PNG・WEBPで利用できると説明しています。モノクロ、カラー、テキスト、アバターの各スタイルや、IDからロゴを取得するコンポーネントも案内されています。

## 目的・背景

- AI関連ブランドのロゴをアプリに組み込みやすくすることを目的として、モデル、プロバイダー、AIアプリのロゴを収録しています。

## 依存関係

- README記載のReact向け導入手順では、`@lobehub/icons`と`@lobehub/ui`をインストールします。`@lobehub/ui`はpeer dependencyで、React 19（`react` / `react-dom`）が必要です。

## 実行条件

- Reactで使う場合はReact 19が必要です。React Native / Expo向けには`@lobehub/icons-rn`と`react-native-svg`、Vue 3向けには`@lobehub/icons-vue`がREADMEに案内されています。CDN経由のSVG、PNG、WEBP利用例も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: Lobe Icons リポジトリのコードに適用されるライセンスは MIT License。GitHubのREADMEは「This project is MIT licensed」と記載。収録される各社ブランドロゴ画像そのものへの適用は、確認した資料からは特定できない。（出典: https://github.com/lobehub/lobe-icons）
商用利用: コードについてはMIT Licenseの条件に従う利用が可能で、複製・改変・配布・サブライセンス・販売を許容する条項がある。配布時は著作権表示と許諾表示を含める必要がある。作品内での利用やロゴ素材自体の再配布について、個々の収録ブランド素材に対する許可は確認できず、コードのMIT条件から推測できない。（出典: https://github.com/lobehub/lobe-icons/blob/master/LICENSE）
クレジット表記: 不明（確認資料に明記なし）。
対応ファイル形式: READMEが案内する静的アイコン形式はSVG、PNG、WEBP。パッケージ一覧では静的SVG、PNG、WEBPの各パッケージと、WEBP形式のアバター画像を記載。（出典: https://github.com/lobehub/lobe-icons）

## 最短手順

- Reactプロジェクトで`npm i @lobehub/icons @lobehub/ui`を実行し、`@lobehub/icons`からアイコンをimportします。READMEの例では`<Claude.Color size={48} />`または`<ModelIcon model="gpt-4o" size={48} />`のように表示します。

## 変更履歴

- 2026-12-26: 初回登録
