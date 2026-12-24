---
name: "We stopped building the product for a week to work on the factory"
genre: "article"
url: "https://gowindmill.com/blog/factory-week/"
published: "2026-12-02"
flags: ["unverified"]
risk_notes: "入力投稿の説明は、指定URLの記事とは別の記事「Why we left Blacksmith and how to build your own CI」（2026-12-17公開）の内容と一致する。指定URLの記事「We stopped building the product for a week to work on the factory」は2026-12-02公開で、Windfarm、EC2 Fleet、Spotインスタンス、CIキャッシュの説明は確認できない。登録内容は指定URLの記事に限定する。記載された改善値は著者の報告であり、独立実測では未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135763958837706820"]
fetched_at: "2026-12-24T04:45:05.647995+00:00"
---

# We stopped building the product for a week to work on the factory

## テーマ

- Windmillの7人のエンジニアチームが、エージェントが作業しやすいコードベースを目指し、1週間プロダクト開発を止めてソフトウェア開発環境を改善した取り組み。

## 著者の主張

- 記事では、技術仕様を実装コードと同じリポジトリで管理し、仕様からの逸脱時に作業を止めるスタック構築用のskillと、各ブランチを新しいエージェントでレビューする流れを説明している。規約を文書だけでなくlintルールとして強制し、型を考慮したlintをtsrsへ移行。テストは実際の振る舞いの変更を検出できるものに絞ったという。共有パッケージの依存整理、フロントエンドとバックエンドの分離、開発用ランタイムの簡素化、変更ファイルに絞ったlintや変更対象サービスだけのビルドも紹介している。著者の報告では、型考慮lintは18.7秒から5.7秒、中央値のCIチェックは4.7分から3.2分、ユニットテスト実行は46秒から23秒になった。

## 裏取り・注意点

- 記事本文と公開日はWindmillの指定記事で確認した。施策と改善数値は著者による報告で、第三者による再現や独立測定は確認していない。入力投稿にあるWindfarmや自前Runnerの話は、指定URLの記事には含まれない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Windmill公式記事「We stopped building the product for a week to work on the factory」: https://gowindmill.com/blog/factory-week/

## 変更履歴

- 2026-12-24: 初回登録
