---
name: "Workstation Fit（就位）"
genre: "other"
url: "https://github.com/BarryBarrywu/workstation-fit"
repo: "BarryBarrywu/workstation-fit"
stars: 60
forks: 5
open_issues: 2
size_kb: 36760
language: "TypeScript"
created: "2026-08-01"
updated: "2026-09-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ruyi3699/status/2123399894593319240"]
fetched_at: "2026-12-25T02:45:22.460792+00:00"
---

# Workstation Fit（就位）

## 出来ること

- 身長から椅子の座面、座位・立位の机上面、画面上端の推奨開始範囲を算出する。座位・立位を切り替え、Three.jsの3D工位で各設定位置を確認できる。足裏、膝、肘、視線を確認して実際の機器を調整する。閲覧距離は50～75 cmを参考範囲とする。READMEによれば計算はブラウザー内で完結し、身長や校正進捗は端末内に保存される。

## 目的・背景

- 中国の成人が一般的なオフィス家具とモニターを設定する際の参考ツール。人体寸法は主にGB/T 10000—2023を参照し、校正規則には職業衛生・人間工学機関の公開資料を補足する。資料の対象範囲外は傾向に基づく推定と明示する。身体比率、靴底、座面の沈み込み、機器寸法などに応じた調整が必要で、専門的な人間工学評価や医療助言の代替にはならない。

## 依存関係

- Astroを静的ページとビルド、TypeScriptを計算・状態・操作、Three.jsを3Dシーンに使用する。テストにはVitestとPlaywrightを使用する。READMEによればデータベース、アカウント、バックエンドサービスは不要。ソースコードとBlender PythonスクリプトはMIT、オリジナルのコンセプト画像、Blenderシーン、レンダリング、テクスチャ、GLBモデルはCC BY 4.0と記載されている。素材使用時の指定表記は「Workstation Fit visual assets by Barry Wu.」。

## 実行条件

- ローカル実行にはNode.jsとnpmが必要。キーボード操作、動きを減らす設定、WebGLがない場合の代替表示に対応するとREADMEに記載されている。Node.jsの必要バージョン、対応OS、日本語対応は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリで npm install を実行し、続いて npm run dev を実行する。端末に表示されたローカルURLを開き、身長を入力する。座位・立位を切り替え、3D工位と身体チェックを参考に実機を調整する。オンライン版は https://fit.barrybarrywu.cn 。

## 変更履歴

- 2026-12-25: 初回登録
