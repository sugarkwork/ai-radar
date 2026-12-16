---
name: "Weight-Space Reading"
genre: "article"
url: "https://alphaxiv.org/abs/2611.weight-space-reading-language-models"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "記載された精度・比較結果は論文著者の報告であり、独立した再現確認ではない。実験は限られたモデル・編集条件で行われ、著者も小規模なサンプル、実行間変動を含まない信頼区間などの制約を記載している。"
type: "article"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ai_hakase_/status/2121773186425487804"]
fetched_at: "2026-12-16T21:37:47.483567+00:00"
---

# Weight-Space Reading

## テーマ

- ニューラルネットワークの重みと編集内容を調べた言語モデルが、対象モデルを実行せずに編集後の振る舞いを予測できるかを評価する「weight-space reading」の研究。

## 著者の主張

- 著者らはQwen3.8-27B、Qwen3.5-9B、Muse-Glimmer-30Bを使い、重みとCPU上のPythonツールを使う条件と、編集のテキスト説明だけを使う条件などを比較したと報告している。微細な編集に対する27Bのbalanced accuracyは重みアクセス条件で0.730、テキスト説明条件で0.578だった一方、自己の重みを読む優位性は確定的でなく、Muse-30Bでは調べた40編集に測定可能な振る舞い変化がなかったのに読者は変化を予測することが多かったという。これらは著者の実験結果の報告であり、一般に予測が信頼できることを示すものではない。

## 裏取り・注意点

- 記事は読み手が対象モデルをforward passで実行せず、重みを読み取りながら編集の効果を予測する実験設定を説明している。正解ラベルは別途、編集済みモデルを実行して測定したもの。破壊的編集の評価は損傷検出になりうると著者らは注意し、微細編集の標本数や単一のモデル組み合わせ、実行間変動を含まない信頼区間なども限界として挙げる。実験の独立再現は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Weight-Space Reading — alphaXiv](https://alphaxiv.org/abs/2611.weight-space-reading-language-models)

## 変更履歴

- 2026-12-16: 初回登録
