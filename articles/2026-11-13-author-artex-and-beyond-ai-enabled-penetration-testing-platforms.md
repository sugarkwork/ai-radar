---
name: "ARTEX and beyond: AI-enabled penetration testing platforms"
genre: "article"
url: "https://blog.talosintelligence.com/artex-and-beyond/"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "Talosは同一インフラでのツールの同時観測だけでは、ARTEXによる呼び出しや同一攻撃者による運用を確定できないと明記している。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mingzi206/status/2123325840998138102"]
fetched_at: "2026-12-25T00:57:29.394524+00:00"
---

# ARTEX and beyond: AI-enabled penetration testing platforms

## テーマ

- ARTEXなどのAI対応ペネトレーションテスト基盤の悪用事例と、観測された活動に対する防御・検知の指針。

## 著者の主張

- TalosはARTEXが計画担当と実行担当のエージェントを使い、外部セキュリティツールを調整すると説明する。ARTEX関連のC2 IPアドレスを2,500件超特定したと報告し、認証情報の悪用や権限変更などの事例を紹介している。

## 裏取り・注意点

- 記事のCoverage節にはSnort 3の7:78、Snort 2の1:67496などが掲載され、両ルールは既定で無効のPOLICYルールと説明されている。IOCのGitHubリンクも掲載。Talosはツールの同時観測から因果関係を確定できないと明記し、検知を端末・ネットワークの活動と組み合わせるよう推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cisco Talos、2026年11月13日公開。https://blog.talosintelligence.com/artex-and-beyond/

## 変更履歴

- 2026-12-25: 初回登録
