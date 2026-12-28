---
name: "Cue free components"
genre: "link-asset"
url: "https://github.com/madewithcue/cuedesign"
repo: "madewithcue/cuedesign"
license: "unknown"
stars: 306
language: "TypeScript"
created: "2026-12-25"
updated: "2026-12-26"
forks: 26
open_issues: 0
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 4484
archived: false
flags: ["unverified"]
risk_notes: "READMEはライセンスを「MIT + Commons Clause」と表示していますが、再利用・商用利用・帰属表示の具体的条件は添付資料だけでは確定できません。利用前に公式のライセンス本文を確認してください。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2137564394179412242"]
fetched_at: "2026-12-28T22:30:01.206951+00:00"
---

# Cue free components

## 出来ること

- READMEによると、ReactとWeb向けの77個のUIコンポーネントを公開。各コンポーネントにコードと、AIコーディングエージェントで再構築するためのPROMPT.mdが付属します。React 18/19に対応するとREADMEに記載されています。

## 目的・背景

- 作者は、プレミアム素材を購入できない人にも品質の高いUI素材を提供することを、無料コンポーネント公開の理由としてREADMEに記載しています。

## 依存関係

- shadcn CLI経由で導入すると、コンポーネントのコードをコピーし、必要なパッケージを追加するとREADMEに記載されています。CLIを使わない場合はcomponents/内の.tsxをコピーし、ファイル先頭でimportされるパッケージを導入します。

## 実行条件

- README記載の対象はReact 18または19。TypeScript対応の表示があります。各コンポーネントで必要なパッケージは異なり、READMEは個別ファイルのimportを確認するよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 対象: CueのReactコンポーネントコードとAI prompts。名称: MIT + Commons Clause, credit required（リポジトリ独自のLICENSE表記）。版番号は明記なし。原文: “MIT + Commons Clause, credit required” および “The license covers the component code and prompts only.”（出典: https://github.com/madewithcue/cuedesign/blob/main/LICENSE）
商用利用: 対象: コンポーネントを使って作るWebサイト、アプリ、製品、受託制作は商用利用可。ただしCueへの表示クレジットとコピーした各ファイル先頭のCueコメントが必要。コンポーネント自体は、単体または主な価値がコンポーネントにあるライブラリ・UI kit・テンプレート等として販売、サブライセンス、再配布不可。原文: “You may sell the products you build with the components, and do paid client work with them.” / “You may not sell, sublicense or redistribute the components themselves...”（出典: https://github.com/madewithcue/cuedesign/blob/main/LICENSE）
クレジット表記: 対象: Cueコンポーネントを利用するWebサイト、アプリ、製品。必要。Cue（cuedesign.space）への見つけやすい表示リンクをフッター、About、クレジット画面、README等に掲載し、コピーした各ファイル先頭のCueコメントを保持する。READMEのクレジット掲載要件は確認できるが、利用許諾文そのものを同梱する要件は記載されていない。（出典: https://github.com/madewithcue/cuedesign/blob/main/LICENSE）
対応ファイル形式: 対象: 配布コンポーネントコードとプロンプト。READMEは各コンポーネントをプロジェクトへコピーする単一の `.tsx` ファイルとして案内し、各コンポーネントに `PROMPT.md` があると記載。READMEはReact 18または19を案内。拡張子・形式の明記はこの範囲に限る。（出典: https://github.com/madewithcue/cuedesign）

## 最短手順

- 使いたいコンポーネントのフォルダ名に置き換えて、`npx shadcn@latest add madewithcue/cuedesign/agent-budget`を実行します。導入後、コンポーネントをReactページから読み込みます。AIコーディングエージェントで自作する場合は、対象フォルダのPROMPT.mdを渡します。

## 変更履歴

- 2026-12-28: 初回登録
