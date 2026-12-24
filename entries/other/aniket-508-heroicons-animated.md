---
name: "heroicons-animated"
genre: "other"
url: "https://github.com/Aniket-508/heroicons-animated"
repo: "Aniket-508/heroicons-animated"
license: "MIT"
stars: 219
language: "TypeScript"
created: "2026-01-03"
updated: "2026-12-24"
forks: 6
open_issues: 3
commits_30d: 35
commit_cadence: "daily"
commits_90d: 35
size_kb: 9771
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/awe0_io/status/2135983423227658336"]
fetched_at: "2026-12-24T17:36:38.975586+00:00"
---

# heroicons-animated

## 出来ること

- Heroiconsをアニメーション付きアイコンとして、React、Vue、Svelte、Solid、Angular、React Native、Preact、Astro、Hono、SwiftUI、Jetpack Compose、Flutterなどで利用できます。READMEではWeb向けにCSSとMotion/各プラットフォーム相当のアニメーション方式を案内し、静的SVG版も掲載しています。

## 目的・背景

- READMEは、Heroiconsをアニメーション化したプロジェクトとして紹介しています。元プロジェクトとしてlucide-animated、アイコンのクレジットとしてHeroiconsを挙げています。

## 依存関係

- WebパッケージにはCSS方式とMotion系方式があります。READMEではCSSをゼロ依存の既定方式と説明しています。Motion方式の依存はパッケージごとに異なり、例としてReactはmotion、Vueはmotion-v、Solidはsolid-motiononeを案内しています。React Nativeはreact-native-reanimatedを使用します。静的SVG版はJavaScript不要とされています。

## 実行条件

- READMEの導入例はpnpmを使用し、対象フレームワークやパッケージに応じた依存を追加します。Honoではアイコンをサーバー側で描画し、ホバーアニメーションを有効にするにはクライアント側でattachAnimations()を呼ぶ手順が記載されています。個別環境での実行確認はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Reactの例では `pnpm add @heroicons-animated/react motion` を実行し、`@heroicons-animated/react`からBeakerIconをimportしてコンポーネント内に配置します。静的SVGを使う場合は `@heroicons-animated/static` を追加し、配布されるアイコンSVGをHTMLへコピーする例がREADMEにあります。

## 変更履歴

- 2026-12-24: 初回登録
