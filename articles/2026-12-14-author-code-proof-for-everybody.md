---
name: "Code Proof For Everybody"
genre: "article"
url: "https://research.meta.ai/blog/code-proof-for-everybody"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "記事中のApacheの証明例、公開物、社内プロジェクトでの結果はMeta側の報告であり、ここでは独立に再現・検証していない。証明の保証範囲は形式化された仕様とモデル内で、記事もApache例についてファイルシステムのシンボリックリンク解決までは保証しないと説明している。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tetumemo/status/2132838398432059784"]
fetched_at: "2026-12-26T08:41:48.850287+00:00"
---

# Code Proof For Everybody

## テーマ

- Lean proof assistant上でHoare Logicを用いてプログラムの性質を形式化・証明するLeanified Hoare Logic（LHL）と、実コードへの適用方法を解説するMeta AI Researchの記事。

## 著者の主張

- 記事によると、MetaはMuse CodeとMuse Wonderを使い、Apache HTTP Server 2.4.51のパス処理コードについて、対象仕様の範囲で、マッチした結果のパスに「.」「..」セグメントが含まれないことをLeanで証明した。CertはCompCertのC意味論を用いる方式、Flightは対象プログラム向けの意味論をLLMで生成してコンパイラ適合テスト等で確認する方式、BreezeはプログラムをLHLへ写像する方式として紹介されている。記事はProofCert、LHL、code-proofなどの公開リポジトリも案内している。

## 裏取り・注意点

- ここで確認した技術内容と結果はMeta自身の記事の記述に基づく。Apache例の証明は構築されたパス文字列の性質を対象とし、シンボリックリンク等を含むファイルシステムの解決動作を保証しない。また、記事は形式的証明が仕様や意味論の不備を取り除くものではないと説明している。公開物の個別リポジトリのREADMEやライセンス条件はこの確認では調査していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Meta AI Research, “Code Proof For Everybody” — https://research.meta.ai/blog/code-proof-for-everybody

## 変更履歴

- 2026-12-26: 初回登録
