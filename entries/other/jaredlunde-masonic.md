---
name: "masonic"
genre: "other"
url: "https://github.com/jaredLunde/masonic"
repo: "jaredLunde/masonic"
license: "MIT"
stars: 1415
language: "TypeScript"
created: "2019-03-27"
updated: "2026-01-31"
forks: 63
open_issues: 41
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1206
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明は作者による記載で、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2137043656989114782"]
fetched_at: "2026-12-27T18:58:18.084947+00:00"
---

# masonic

## 出来ること

- Reactアプリ向けの可変高さ masonry グリッドを表示する。READMEによると、表示範囲に応じてセルを仮想化し、コンテナ幅に合わせて列数を変更する。画像などでセル内容のサイズが変わった場合の再計算にも対応すると説明されている。

## 目的・背景

- Brian Vaughnのreact-virtualizedを基にし、react-windowにも着想を得た仮想化 masonry グリッドとして説明されている。

## 依存関係

- README記載の実装例ではReactとmasonicをimportして使用する。その他の依存関係は添付READMEで確認できる範囲に記載がない。

## 実行条件

- Reactアプリで利用するTypeScript製ライブラリ。READMEには npm i masonic の導入コマンドとJSXの使用例がある。対応するReactのバージョンやOS要件はREADMEで確認できる範囲に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm i masonic`で導入し、`import { Masonry } from "masonic"`として読み込む。`items`と`render`を渡して`<Masonry items={items} render={MasonryCard} />`の形で表示する。

## 変更履歴

- 2026-12-27: 初回登録
