---
name: "CPython 0-Day Vulnerabilities Threaten the AI Supply Chain"
genre: "article"
url: "https://runsybil.com/blog/cpython-0-day-vulnerabilities-threaten-the-ai-supply-chain"
published: "2026-11-03"
flags: ["unverified"]
risk_notes: "記事のサンドボックス脱出・コード実行の実証や、各組織の対応に関する記述はRunSybilの報告。CPythonのissueはクラッシュにつながる不具合を記録しているが、記事の攻撃影響全体を独立に確認する資料ではない。記事公開後の2026-12-01付RunSybil記事はHugging Face Transformers 5.22.2以降の緩和策を案内しているため、元記事の「未修正」記述は公開時点の説明として読む必要がある。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2119568655239303566"]
fetched_at: "2026-12-04T10:30:39.854306+00:00"
---

# CPython 0-Day Vulnerabilities Threaten the AI Supply Chain

## テーマ

- CPythonのGenericAliasにおける型パラメータ置換の不整合を利用し、Jinjaのチャットテンプレート用サンドボックスからコード実行へ至るとRunSybilが報告した脆弱性調査。モデルに同梱されたテンプレートを処理する推論環境のサプライチェーンリスクを扱う。

## 著者の主張

- RunSybilは、キャッシュ後に引数へ`__typing_subst__`が追加されると、CPythonの置換処理がキャッシュ内にない引数を検索して`-1`を得ると説明する。release buildではその値が配列添字に使われ、メモリ上の値をPythonオブジェクトとして扱える場合があり、Jinja ImmutableSandboxEnvironmentから推論サーバー上のコード実行につながったと主張している。実験ではバックドアを仕込んだQwen/Qwen2.5-0.5B-InstructのテンプレートをvLLMで処理させたと記す。

## 裏取り・注意点

- CPythonの公開issueは、GenericAliasのパラメータがキャッシュ後に変化した際、`tuple_index()`が-1を返しrelease buildで不正な添字として使われ、プロセスがクラッシュしうると記録している。これは記事の不具合機構を裏付けるが、記事が述べるサンドボックス脱出や各推論サービスへの影響を独立に立証するものではない。RunSybilは2026-12-01の記事で、Hugging Face Transformers 5.22.2以降に緩和策が含まれると案内している。記事の発表後に対応状況が変わっているため、対象環境では現在の公式リリースと設定を確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- RunSybilの元記事（公開日・技術説明）: https://www.runsybil.com/blog/cpython-0-day-vulnerabilities-threaten-the-ai-supply-chain
CPythonの公開issue（GenericAliasの不整合と不正な添字の記録）: https://github.com/python/cpython/issues/155752
RunSybilの後続記事（Transformers 5.22.2以降の緩和策に関する報告）: https://www.runsybil.com/blog/hugging-face-patches-runsybil-discovered-ai-supply-chain-bug
Transformers v5.22.2リリース（Jinjaサンドボックス強化の記載）: https://github.com/huggingface/transformers/releases/tag/v5.22.2

## 変更履歴

- 2026-12-04: 初回登録
