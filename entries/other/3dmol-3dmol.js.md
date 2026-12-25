---
name: "3Dmol.js"
genre: "other"
url: "https://github.com/3dmol/3Dmol.js"
repo: "3dmol/3Dmol.js"
flags: ["unverified"]
risk_notes: "READMEはBSDライセンスと記載するが、BSDの条項数・版は明記していない。ホスト版は開発に追従するため、再現性が必要な場合はバージョン固定を推奨している。 GitHub APIでライセンスを確認できていません。"
stars: 1048
forks: 230
open_issues: 25
size_kb: 1101440
language: "Jupyter Notebook"
created: "2014-10-02"
updated: "2026-12-23"
archived: false
license: "unknown"
commits_30d: 52
commits_90d: 86
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136257617186197509"]
fetched_at: "2026-12-25T05:05:44.649314+00:00"
---

# 3Dmol.js

## 出来ること

- WebGLで分子を表示するJavaScriptライブラリ。PDB、SDF、MOL2、XYZ、CIF、PyMOLセッションなどを読み込み、球、棒、線、カートゥーン、分子表面を表示できる。原子属性による選択・着色、ラベル、クリック操作、幾何形状の追加にも対応する。

## 目的・背景

- 分子ビューアをWebページに埋め込む、ホスト型ビューアとして使う、既存のWebアプリケーションに組み込む用途を想定している。ノートブック向けにはpy3Dmolへの案内がある。

## 依存関係

- JavaScriptのビューアをWebページから利用できる。READMEの例ではjQueryを使うが、createViewerにはDOM要素またはID文字列も渡せるため、jQueryは必須ではない。

## 実行条件

- ビューアの配置先には幅と高さが必要。ソースのビルド・テストにはNode.js 24とnpm 10以降を使用する。配布版を利用する場合はREADMEに示されたJavaScriptバンドルを読み込む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 3Dmol.jsのバンドルを読み込み、幅と高さのある要素を用意する。$3Dmol.createViewerでビューアを作成し、$3Dmol.downloadでPDB構造を読み込む。成功時にsetStyleで表示形式を設定し、renderで描画する。downloadのコールバックは失敗時にも呼ばれるため、明示的なエラー処理にはPromise形式を使う。

## 変更履歴

- 2026-12-25: 初回登録
