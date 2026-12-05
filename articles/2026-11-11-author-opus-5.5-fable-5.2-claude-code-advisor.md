---
name: "Opus 5.5＋Fable 5.2をClaude Codeのadvisorとして使う方法"
genre: "article"
url: "https://x.com/wquguru/status/2120366072910282765"
published: "2026-11-11"
flags: ["unverified"]
risk_notes: "記事にあるPythonバグ修正の費用比較（Fable 5.2 $1.87、Opus $0.97等）の評価条件・算出根拠は確認できず、著者の実測・所感であり独立検証ではない。公式文書上、Fable 5.2をadvisorに使うにはClaude Code v2.1.321以降とFable利用権が必要。"
type: "article"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/wquguru/status/2120729106728034696"]
fetched_at: "2026-12-05T10:34:03.668781+00:00"
---

# Opus 5.5＋Fable 5.2をClaude Codeのadvisorとして使う方法

## テーマ

- Claude CodeでOpus 5.5を主モデル、Fable 5.2をadvisorとして使う設定と、effortの選び方。

## 著者の主張

- 著者は、Opus 5.5をmediumで主に使い、難しい作業でFable 5.2をadvisorとして有効にする構成が、性能と利用枠のバランスを取りやすいと述べている。また、Fable単独利用時のeffortについて、lowは明確な依頼やsub agent、mediumは日常的なコード作業、highは難しいコードや長い作業向けと提案している。これらは著者の評価・提案であり、独立した実測結果ではない。

## 裏取り・注意点

- 記事に記載された操作は、Claude Codeを最新版にし、主モデルをOpus 5.5のmediumに設定してから「/advisor fable」を入力するというもの。必要に応じて「/effort」でeffortを変え、「/advisor off」でadvisorを停止する。公式文書では、Fable 5.2をadvisorにするにはClaude Code v2.1.321以降とFableへのアクセスが必要とされる。記事の費用比較は対象タスク、実行条件、料金計算の内訳を確認できない。prompt cacheへの影響に関する記事中の記述も、今回確認した公式advisor文書では裏付けを確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事： https://x.com/wquguru/status/2120366072910282765
公式Claude Code advisor文書： https://code.claude.com/docs/en/advisor

## 変更履歴

- 2026-12-05: 初回登録
