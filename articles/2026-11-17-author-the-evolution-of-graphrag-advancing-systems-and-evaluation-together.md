---
name: "The evolution of GraphRAG: Advancing systems and evaluation together"
genre: "article"
url: "https://www.microsoft.com/en-us/research/story/the-evolution-of-graphrag-advancing-systems-and-evaluation-together/"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "記事中の比較結果は、ポッドキャストの文字起こしとニュース記事を使った研究評価であり、Foundry IQサービスの測定値ではない。記事はGraphRAG Zeroの検索コンテキスト準備時間を平均0.93秒と報告しているが、回答生成時間は含まない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/super_bonochin/status/2125447342870647068"]
fetched_at: "2026-12-04T11:30:28.229698+00:00"
---

# The evolution of GraphRAG: Advancing systems and evaluation together

## テーマ

- Microsoft ResearchによるGraphRAGの研究経緯と、検索システムおよび評価手法が共に進化してきた過程を紹介する記事。中心となるGraphRAG Zeroは、埋め込みから作るグラフで関連性と代表性のあるコンテキストを構成する方式として説明されている。

## 著者の主張

- 著者らは、GraphRAG Zeroがインデックス時のLLM呼び出しをなくし、設定によっては検索時のLLM呼び出しも不要にできると説明する。記事内の研究評価では、200件の合成質問を使い、50チャンクの検索予算で、グローバル回答のアサーションカバレッジがベクトルRAGの53.4%に対してGraphRAG Zeroは57.4%、回答生成を除く検索コンテキスト準備時間は平均0.93秒だったと報告している。これらは記事著者による研究結果の報告で、Foundry IQ自体の実測値ではない。

## 裏取り・注意点

- 記事はGraphRAG Zeroの比較対象、質問数、検索予算、対象データ（ポッドキャスト文字起こしとニュース記事）を記載している。また、評価では同じ埋め込みモデルと回答生成モデルを用い、各質問につき回答を1つ生成したと説明する。報告値はこの研究条件下の結果であり、別データや製品環境で同じ性能が得られることを示すものではない。記事には、GraphRAG ZeroがFoundry IQの選択肢として利用可能との記載もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Microsoft Research公式記事（公開日・技術説明・研究評価）: https://www.microsoft.com/en-us/research/story/the-evolution-of-graphrag-advancing-systems-and-evaluation-together/

## 変更履歴

- 2026-12-04: 初回登録
