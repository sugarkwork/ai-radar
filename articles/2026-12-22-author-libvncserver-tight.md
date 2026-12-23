---
name: "LibVNCServer の Tight エンコーダーにおけるヒープ破壊"
genre: "article"
url: "https://github.com/LibVNC/libvncserver/security/advisories/GHSA-h6cx-vwvv-2xf4"
published: "2026-12-22"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2135558166586990888"]
fetched_at: "2026-12-23T09:15:54.421866+00:00"
---

# LibVNCServer の Tight エンコーダーにおけるヒープ破壊

## テーマ

- LibVNCServer 0.9.15 の Tight エンコード処理におけるヒープバッファオーバーフロー（CVE-2026-157866）。

## 著者の主張

- 勧告では、クライアント指定の画素形式の整合性が確認されず、バッファの確保と処理で異なる値が使われると説明している。報告者は試験で領域外の読み書きと情報漏えいを観測し、クラッシュやコード実行の可能性を挙げている。

## 裏取り・注意点

- 公式勧告の影響版欄は 0.9.15。修正済み版欄にはコミット 1183e8a628afaaf74ff9cb8f613352b6e3584f15 が記載され、リリース番号は示されていない。勧告の再現条件は認証済みクライアント。実測結果は報告者の記述であり、独立検証は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- LibVNC 開発元の GitHub Security Advisory GHSA-h6cx-vwvv-2xf4。

## 変更履歴

- 2026-12-23: 初回登録
