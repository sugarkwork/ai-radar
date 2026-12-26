---
name: "The extended Riemann hypothesis: verification status"
genre: "article"
url: "https://math.mit.edu/~drew/erh/"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "ページは12月24日に追加した再実行結果と、12月12日時点の結果を区別している。Lean上のチェック合格は、数学的な命題と原論文の主張が一致することまでは確定しない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Romka2x/status/2132251610881335347"]
fetched_at: "2026-12-26T22:28:09.578311+00:00"
---

# The extended Riemann hypothesis: verification status

## テーマ

- Lean形式で記述された拡張リーマン予想などの形式的証明について、ビルド、定理の依存公理、複数のカーネルによるチェック、隔離環境での再実行を記録した検証状況ページ。

## 著者の主張

- Andrew Sutherlandは、OpenAIの`openai/math`の指定コミットから構成したExtended Riemann Hypothesisの成果について、Lean 4.34.1等の環境情報、チェック項目、結果を提示している。ページには、2026年12月24日にネットワークを遮断したビルド機と別ゾーンのチェック機を使って再実行し、16件すべてのチェックが通ったと記載されている。これは著者の報告であり、ここで独立に再実行した結果ではない。

## 裏取り・注意点

- ページには、OpenAIのチャレンジファイルに書かれた命題をチェックしたのであり、その命題が論文の主張を表すかどうかはチェックで確定しない、と明記されている。著者は2026年12月24日の再実行結果が、12月12日時点で公開した結果と同じだったと記載している。再現を試みる場合は、ページが示すコミット、Lean・Mathlibの版、チャレンジファイル、チェック手順を個別に確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Andrew Sutherland (MIT), The extended Riemann hypothesis: verification status](https://math.mit.edu/~drew/erh/)

## 変更履歴

- 2026-12-26: 初回登録
