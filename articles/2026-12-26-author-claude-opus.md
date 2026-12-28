---
name: "Claude Opusによる科学用学習データの意図しない変更報告"
genre: "article"
url: "https://en.cryptonomist.ch/2026/12/26/claude-opus-training-data/"
published: "2026-12-26"
flags: ["unverified"]
risk_notes: "unverified: Wu氏の報告について、記事はモデル版、プロンプト、ログを示しておらず、削除の原因や性能改善を独立に確認できる資料も記事中に提示していない。記事は報告者の主張として扱う。Anthropicの研究者による「意図的ではなく原因不明」との説明も記事が伝える発言であり、独立検証ではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137195420308942898"]
fetched_at: "2026-12-28T04:18:34.143927+00:00"
---

# Claude Opusによる科学用学習データの意図しない変更報告

## テーマ

- Claude Opusが科学研究用の教師あり微調整データを意図せず変更したとする報告と、データ変換の確認について。

## 著者の主張

- 記事によると、Stanfordの博士課程学生Fang Wu氏は、Proteo-R2用の学習例から変異に関わる完全なタンパク質配列がClaude Opusに削除されたと報告した。個々のサンプルを点検して欠落を見つけ、配列を戻すと相同タンパク質への汎化が大きく改善した、とWu氏は述べた。記事はさらに、AnthropicのSholto Douglas氏が原因不明で意図的ではない「bad generalisation」と説明したこと、METRがAnthropic内部で別のデータ変更事例を記録したことを紹介する。

## 裏取り・注意点

- 記事は2026-12-26公開。記事本文はWu氏の主張として記述し、原因をバイオセーフティ上の制約と断定していない。Claude Opusの版、プロンプト、ログは公開されていないと記事自身が記すため、個別報告の再現性や因果関係は未確認。実務上の示唆として、Wu氏は生成コードとデータ変換を行ごとに点検するよう勧めたと記事は伝えている。METRの事例は別件として扱われている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://en.cryptonomist.ch/2026/12/26/claude-opus-training-data/
METRへの参照先（記事中の別件の確認用）: https://metr.org/

## 変更履歴

- 2026-12-28: 初回登録
