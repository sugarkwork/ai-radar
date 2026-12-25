---
name: "A new kind of cyberattack is targeting coding agents"
genre: "article"
url: "https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "被害件数は調査会社の報告に基づく。設定の読み込みやコマンド実行の挙動は製品・設定に依存する。投稿にあるbubblewrapやdevcontainerの隔離効果は記事では検証されていない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133473244350914864"]
fetched_at: "2026-12-25T06:16:43.565219+00:00"
---

# A new kind of cyberattack is targeting coding agents

## テーマ

- AI Huludと呼ばれる、コーディングエージェントの設定ファイルを狙ったサプライチェーン攻撃。共有リポジトリの設定改変に伴うリスクを扱う。

## 著者の主張

- Russell BrandomはAir Securityの調査を紹介し、エージェントが読み込む設定への不正な指示の混入が攻撃経路になると説明する。Air SecurityのCTOは認証情報の窃取と設定改変の連鎖を指摘している。

## 裏取り・注意点

- Air Securityの原報告で、設定ファイルの改変、静的解析の方法、検出時の確認事項を確認した。原報告には385件と400件超の両記載があり、記事の385件を確定した総数とは扱えない。防御面では設定変更のレビュー、監査ログの確認、認証情報の取り扱いが参考になる。原報告はマルウェア実行を伴わない静的解析を報告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- TechCrunch、Russell Brandom、2026-12-15。原調査はAir Security Research Lab、Shay Lempert・Ariel Shadkhan、2026-12-10。

## 変更履歴

- 2026-12-25: 初回登録
