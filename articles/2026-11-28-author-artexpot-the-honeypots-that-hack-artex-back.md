---
name: "ArtexPot: the honeypots that hack Artex back"
genre: "article"
url: "https://nebusec.ai/research/artexpot/"
published: "2026-11-28"
flags: ["malicious", "unverified"]
risk_notes: "記事は対象エージェントの環境で任意コードを実行する仕組みとリバースシェルの取得を報告している。無許可の環境への適用は危険。 記事にはエージェント側でのコード実行を伴う能動的な反撃研究が含まれる。著者の実験結果は独立検証されていない。公開環境への反撃には権限・法的な問題がある。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/wquguru/status/2135044628617597103"]
fetched_at: "2026-12-22T14:07:38.161551+00:00"
---

# ArtexPot: the honeypots that hack Artex back

## テーマ

- AI エージェントが外部サイトのデータや配布物を扱う際の信頼境界を、NebuSec のハニーポット研究を通じて検討する記事。ツールの欠陥、データ処理時の暗黙の実行、意図的なコード実行という三分類を扱う。

## 著者の主張

- 著者は ARTEX 0.3.15 と 2 種類のモデルを使用し、最初の 6 種類で 36 回中 33 回、追加の SDK 事例で 8 回中 8 回の検証成功を報告している。直接のプロンプト注入は 8 件中成功 0 件と述べる。防御策としてワーカーからの秘密情報の除去、使い捨てサンドボックス、送信先制限、実行層でのスコープ制御を提案している。

## 裏取り・注意点

- 公式記事と公式リポジトリの README で研究対象と評価概要の一致を確認した。数値は著者の報告であり、独立実測や実用・再現性の確認は行っていない。記事の公開日より後の 11 月 30 日の観測も本文に含まれる。更新日は確認できず、初版と現在の記述の関係は不明。公開リポジトリの README は非商用ライセンスと許可された管理環境での利用に限定する旨を明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [NebuSec 研究記事](https://nebusec.ai/research/artexpot/)
[公式 README](https://github.com/NebuSec/ArtexPot/blob/main/README.md)

## 変更履歴

- 2026-12-22: 初回登録
