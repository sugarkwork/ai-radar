---
name: "BodyVista"
genre: "other"
url: "https://github.com/FreedomIntelligence/BodyVista"
repo: "FreedomIntelligence/BodyVista"
license: "MIT"
stars: 233
language: "JavaScript"
created: "2026-10-29"
updated: "2026-11-10"
forks: 46
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 21
size_kb: 304725
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、第三者のコード、3Dモデル、教材にはそれぞれ別のライセンスが適用されます。個々の素材の利用条件は、READMEが案内する出典・ライセンス記録で確認してください。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2124641576026767844"]
fetched_at: "2026-12-27T05:53:39.899451+00:00"
---

# BodyVista

## 出来ること

- READMEでは、人体の2,900構造・12系統を3Dで閲覧でき、選択、段階的な非表示、複数選択、透明化、注目表示で構造や層を見られると説明されています。系統別などの生理デモ、筋肉運動の再生、6つの微視的トピック、5問形式の解剖チャレンジも掲載。回転・移動・拡大縮小、断面表示、描画、ラベル、測定、名称検索と解説・関連構造・参考資料の表示に対応するとREADMEにあります。中国語・英語・日本語のUIと教材、デスクトップ・モバイルのレイアウトを記載。アニメーションや一部の構造は模式表現で、臨床診断や治療判断を目的としないとREADMEに明記されています。

## 目的・背景

- 解剖学と生理学の教育・自主学習向けの3Dインタラクティブ教材。READMEは、空間的な関係、解剖学的な層、生理機能の理解を支援する目的を説明しています。

## 依存関係

- README記載の主な構成は、JavaScript ES Modules・HTML・CSS、Three.js・WebGL・GLTFLoader、Vite 7、npmです。口腔モジュールはTypeScript、Three.js、three-mesh-bvhを使用し、統合された上流モジュールにはZustandとReact依存関係が含まれると記載。オフライン動作ソルバーにはPython 3.13、MuJoCo、NumPy、SciPyを挙げています。

## 実行条件

- ローカル開発にはNode.js 22.12以上とnpmが必要とREADMEに記載。`npm ci`の後、`npm run dev`で起動し、Viteが表示するローカルURLを開きます。`index.html`をファイルシステムから直接開く方法は不可。モデルとサムネイルを含むため、クローンと初回読み込みに時間がかかる場合があり、`assets/`、`thumbs/`、`dental/models/`を保持するよう案内されています。GitHub Pagesへの配置はGitHub Actionsを使う手順が記載されています。

対応言語: 中国語・英語・日本語のUIおよび教育コンテンツに対応するとREADMEに記載。（出典: https://github.com/FreedomIntelligence/BodyVista）
日本語対応: 日本語のUIと教育コンテンツに対応するとREADMEに記載。（出典: https://github.com/FreedomIntelligence/BodyVista）

## 最短手順

- READMEのローカル開発手順: `git clone https://github.com/FreedomIntelligence/BodyVista.git`、`cd BodyVista`、`npm ci`、`npm run dev`。表示されたローカルURLをブラウザーで開きます。

## 変更履歴

- 2026-12-27: 初回登録
