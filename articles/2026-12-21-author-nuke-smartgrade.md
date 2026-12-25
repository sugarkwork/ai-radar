---
name: "Nuke用ノードSmartGradeの機能と使い方"
genre: "article"
url: "https://vfx-desk.com/articles/nukepedia-smartgrade"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "記事に記載されたSmartGradeの機能・対応条件・利用条件は、記事内で配布元の説明として紹介されている内容。配布物を取得しての動作確認や独立検証は未実施で、実用性・再現性は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136354771783327826"]
fetched_at: "2026-12-25T11:51:27.144205+00:00"
---

# Nuke用ノードSmartGradeの機能と使い方

## テーマ

- Nuke用ノードSmartGradeについて、複数の色合わせ方式の比較、対象範囲の指定、時間変化への対応、標準ノードへの書き出しと導入手順をまとめた記事。

## 著者の主張

- 記事は、srcに直したいショット、refに見本を接続してAnalyzeを実行すると、9方式をまとめて計算して切り替えられると配布ページの説明を紹介している。Colour Onlyでsrcの輝度を保つ設定、Only a Partで画像の一部を囲んで比較する方法、mask入力、Moving PlateのAnalyze Range、BakeによるGrade・ColorMatrix・Expressionノードへの書き出しも説明する。導入条件としてNuke 16.0以降のWindows版、BlinkScriptによるGPU処理またはCPU処理、Nukepediaへのサインインが必要と記載。これらは記事が配布元の説明として伝えている内容で、独立実測ではない。

## 裏取り・注意点

- 記事には、srcとrefの接続から解析・方式選択・Bakeまでの具体的な操作説明がある。記事の記述を手順情報として掲載する。記事内でも配布ZIPを開いておらず、Nuke上の動作は試していないと明記されているため、機能の実用性と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK「Nuke の色合わせノード SmartGrade」 https://vfx-desk.com/articles/nukepedia-smartgrade

## 変更履歴

- 2026-12-25: 初回登録
