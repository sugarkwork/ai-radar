---
name: "one-exit"
genre: "other"
url: "https://github.com/wquguru/one-exit"
repo: "wquguru/one-exit"
license: "unknown"
flags: ["malicious", "unverified"]
risk_notes: "READMEはClaude、Google/Gmail/Google Pay、Stripe、Persona、人機验证などへの接続を同一の住宅プロキシ出口にそろえる方法を説明し、AnthropicのIPv6帯を拒否すると明記している。サービスの本人確認・不正対策・接続制御を回避する用途に転用できる具体的な設定を含む。 READMEにはライセンス情報がなく、利用条件は確認できない。作者の説明とREADME記載の確認手順を掲載しており、実機での動作やサービス側での結果は独立確認していない。 GitHub APIでライセンスを確認できていません。"
stars: 302
forks: 28
open_issues: 0
size_kb: 18
language: "Python"
created: "2026-09-22"
updated: "2026-12-12"
archived: false
commits_30d: 2
commits_90d: 11
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/wquguru/status/2123088188680143334"]
fetched_at: "2026-12-24T05:58:28.796126+00:00"
---

# one-exit

## 出来ること

- READMEによると、Clash Party、FlClash、Shadowrocket向けの3種類のテンプレートを使い、住宅HTTPプロキシを中継ノード経由で利用する設定を作れる。作者は、複数端末で同じ接続情報を使い、ページ上で同一の出口IPになることを確認する手順を示している。

## 目的・背景

- 作者は、ClaudeやGoogle関連サービス、決済・本人確認関連サービス、テレメトリー先への接続を同じ住宅プロキシ出口にまとめる構成として説明している。READMEにはAnthropicのIPv6帯を拒否する設定の説明もある。これらは作者の説明であり、各サービスでの効果は独立確認していない。

## 依存関係

- READMEに記載された利用先はmacOSのClash Party、AndroidのFlClash（0.8.85以上）、iOSのShadowrocket。住宅HTTPプロキシのアドレス、ポート、ユーザー名、パスワードが必要。READMEは追加のソフトウェア依存関係を列挙していない。

## 実行条件

- Clash PartyではYAMLの覆写、FlClashではJavaScriptスクリプトのインポートと対象設定への割り当て、Shadowrocketではローカルモジュールの追加とHTTPノードの作成が必要。Clash PartyとFlClashのテンプレート内の接続情報はプレースホルダーなので、利用者が手元で実値に置き換える。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある各テンプレートを対象アプリへ読み込み、住宅HTTPプロキシの接続情報を設定する。Shadowrocketではノード名を`Residential`にし、「代理通过」に中継先を指定する。各端末で同じ住宅プロキシ情報を設定し、README記載の方法で表示IPを照合する。設定更新で手入力値がプレースホルダーに戻る場合があるため、READMEは更新時の注意も記載している。

## 変更履歴

- 2026-12-24: 初回登録
