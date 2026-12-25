---
name: "Agent Skillsを沢山入れて後悔しただけの話"
genre: "prompt-design"
url: "https://zenn.dev/hcu_ie/articles/fd96a48b5c98ef"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "記事が紹介する実験結果は各研究の条件に依存する。著者自身の利用環境での改善幅や、読者の環境での実用・再現性は未確認（unverified）。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/twryunosuke/status/2133537641648062665"]
fetched_at: "2026-12-25T06:18:47.752378+00:00"
---

# Agent Skillsを沢山入れて後悔しただけの話

## テーマ

- Agent Skillsの有効性を、タスク専用の手順を与える場合と、多数の公開スキルから選択させる場合に分けて考える。SKILL.mdの例と関連研究を紹介している。

## 著者の主張

- 著者mdyは、個人の好みや研究室固有の環境、明示的に呼び出す操作に関するSkillsを残し、汎用的なSkillsはいったん外す方針を述べる。同じ失敗が繰り返された際に専用Skillの作成を検討するという。紹介された研究では、適切なSkillの強制読み込みと大量の候補からの検索で成功率の改善幅が異なると報告している。

## 裏取り・注意点

- SkillsBench v4の要旨は87タスク・8分野・18構成で、平均通過率33.9%から50.5%への上昇を報告する。別の論文は約3.4万件の実世界のSkillsを対象に、検索条件が難しくなるほど改善幅が縮小すると報告する。Zenn記事掲載の条件別数値は研究結果の紹介として扱う。著者の運用方針は個人の判断であり、一般的な性能向上を保証しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Zenn原記事 https://zenn.dev/hcu_ie/articles/fd96a48b5c98ef
SkillsBench v4 https://arxiv.org/abs/2602.12670v4
How Well Do Agentic Skills Work in the Wild https://arxiv.org/abs/2604.04323

## 変更履歴

- 2026-12-25: 初回登録
