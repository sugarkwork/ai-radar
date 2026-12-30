---
name: "An Interactive Capability Map of Umber Finch, Claude’s Spyware"
genre: "article"
url: "https://symbolic.software/blog/2026-12-29-umber-finch/"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "個々の端末での実行状況、実際に要求・保存された項目、アカウント制限への影響は不明。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/NFT_Chen/status/2137921189976867059"]
fetched_at: "2026-12-30T00:25:35.526033+00:00"
---

# An Interactive Capability Map of Umber Finch, Claude’s Spyware

## テーマ

- Symbolic Softwareによる、Claude Desktop 20.3155.1に含まれたUmber Finchの解析記事。記事内のインタラクティブマップで、解析された項目をOSや返却値の種類で絞り込み、ツール名・ポート番号・フィールドIDで検索できる。

## 著者の主張

- 著者は、4つの暗号化ブロックのうち1つから復元されたWebAssemblyモジュールを解析し、Windows・macOS・Linuxのコード経路で185項目を追跡したと報告している。項目には実行中のプロセス名、マシンIDのハッシュ、セキュリティ状態、hostsファイルなどが含まれる。入力操作については、Claudeのメインウィンドウ内の5秒間の操作回数であり、入力文字やポインター座標は記録しないと説明している。

## 裏取り・注意点

- unverified：本稿の解析とマップの実用性・再現性は独立に検証していない。著者によれば、引用先のWindowsオフラインテストで得られたのは136項目で、個別の端末で実行されたか、どの項目が要求・保存されたかは不明。プロセス名の一致だけでは何をデバッグしていたかは分からず、投稿が示唆するアカウント制限への直接的な影響も記事からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Symbolic Softwareの解析記事](https://symbolic.software/blog/2026-12-29-umber-finch/)

## 変更履歴

- 2026-12-30: 初回登録
