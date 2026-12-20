---
name: "fflate"
genre: "other"
url: "https://github.com/101arrowz/fflate"
repo: "101arrowz/fflate"
stars: 3140
forks: 149
open_issues: 11
size_kb: 5551
language: "TypeScript"
created: "2020-08-29"
updated: "2026-12-07"
archived: false
license: "MIT"
commits_30d: 22
commits_90d: 22
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T20:33:49.365529+00:00"
---

# fflate

## 出来ること

- JavaScriptでDEFLATE、GZIP、Zlibの圧縮・展開とZIPアーカイブを扱うライブラリ。READMEではストリーミング、非同期処理、4GB超のファイル対応も機能として挙げている。

## 目的・背景

- 公式READMEは、圧縮・展開を小さなパッケージで提供することを目的として説明している。README記載の他ライブラリとの速度・サイズ比較は作者側の説明であり、ここでは独立に検証していない。

## 依存関係

- READMEではpure JavaScriptと説明され、ブラウザとNode.jsで利用できるとしている。追加依存関係の記載は確認できない。

## 実行条件

- READMEにはブラウザとNode.jsで動作するとある。ES Modulesが使えない環境向けにCommonJSのrequire例、バンドラーを使わない場合のブラウザ向けESM import例も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmで `npm i fflate` を実行し、必要なAPIだけをimportする。例では `import { gzipSync } from 'fflate'` としてGZIP圧縮APIを読み込む。圧縮・展開APIにはUint8Arrayを渡す。

## 変更履歴

- 2026-12-20: 初回登録
