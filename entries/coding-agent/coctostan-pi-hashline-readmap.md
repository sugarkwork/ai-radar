---
name: "pi-hashline-readmap"
genre: "coding-agent"
url: "https://github.com/coctostan/pi-hashline-readmap"
repo: "coctostan/pi-hashline-readmap"
license: "MIT"
stars: 109
language: "TypeScript"
created: "2026-02-28"
updated: "2026-12-27"
forks: 22
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 6650
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131282914423808094"]
fetched_at: "2026-12-27T20:16:46.750440+00:00"
---

# pi-hashline-readmap

## 出来ること

- Piのread、edit、grep、write、ls、findを置き換え、ast_searchを強化する拡張。ファイル内容由来のLINE:HASHアンカーを使った編集、シンボル単位のナビゲーション、検索結果から編集用アンカーへの移行、対応画像のPi添付読み込み、bash出力のANSIコード除去に対応する。lsとfindは既定ではモデルに提示されず、設定またはtool_searchで読み込める。

## 目的・背景

- READMEは、行番号だけに依存する編集を避け、内容に結び付いたアンカーで編集することや、複数の重複するファイル操作拡張を一つにまとめることを目的として説明している。

## 依存関係

- README記載の実行要件はPi拡張サポートとNode.js 22.19以上。検証ベースラインはPi 1.11.0、TypeBox 1.3.27。

## 実行条件

- Piで `pi install npm:pi-hashline-readmap` を実行して導入する。インストールまたは更新後は `/reload` かPiの再起動が必要。ネイティブWindowsはbest effort対応とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piに `pi install npm:pi-hashline-readmap` で導入し、`write`でファイルを作成して`read`で内容とLINE:HASHアンカーを取得する。取得したアンカーを`edit`の`set_line`に渡して編集する。READMEの例では、読み取り後にファイルが変わっていた場合、誤った行を編集せず不一致を返す。

## 変更履歴

- 2026-12-27: 初回登録
