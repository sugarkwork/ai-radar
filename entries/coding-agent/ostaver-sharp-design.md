---
name: "Sharp Design"
genre: "coding-agent"
url: "https://github.com/ostaver/Sharp-design"
repo: "ostaver/Sharp-design"
license: "MIT"
stars: 24
language: "CSS"
created: "2026-06-03"
updated: "2026-10-16"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 18
size_kb: 54689
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RealMarvelX/status/2138882772701708609"]
fetched_at: "2027-01-01T18:33:42.304741+00:00"
---

# Sharp Design

## 出来ること

- AIエージェントに渡して使う、ウェブサイト向けデザインスキル集です。READMEでは11種のスキルを掲載し、デザイン方針、レイアウト、コンポーネント、デザイントークン、実行時の動作などを各スキルで定義すると説明しています。

## 目的・背景

- READMEの説明では、既成テンプレートを使わず、スキルで定義したデザイン言語をもとにエージェントがサイトを作成する構成です。作者は、各スキルが異なる見た目のサイトを生成することを意図していると述べています。

## 依存関係

- スキル自体はMarkdownファイルで、READMEはモデル非依存と説明しています。生成するサイトのスタックはスキルごとに異なります。例として、AtelierはHTML・CSS・JavaScript・WebGL、ArcadiumはReact・TypeScript・Vite・GSAP・Lenis・Three.jsを挙げています。

## 実行条件

- READMEは、スキルのコンテキスト量を約4,000〜18,000トークンとし、128k以上のコンテキストウィンドウを持つモデルを推奨しています。スキル別の要件は各フォルダーのAbout.mdに記載するとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、使うスキルを選び、そのフォルダー内のSKILL.mdを開きます。ファイルをエージェントのコンテキストに添付するか、貼り付けるか、プロジェクトスキルとして配置し、作成したいサイトの用途とセクションを指示します。

## 変更履歴

- 2027-01-01: 初回登録
