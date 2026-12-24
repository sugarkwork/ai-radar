---
name: "pi-superagent"
genre: "coding-agent"
url: "https://github.com/aicodewith-team/pi-superagent"
repo: "aicodewith-team/pi-superagent"
license: "unknown"
stars: 20
language: "TypeScript"
created: "2026-10-31"
updated: "2026-10-31"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 53
archived: false
flags: ["unverified"]
risk_notes: "READMEは研究段階のコードと説明し、workerは承認プロンプトなしでOSユーザー権限により動作、tool_call guardはサンドボックスではないと明記している。README記載の機能は独立に動作確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123310342616862854"]
fetched_at: "2026-12-24T22:27:12.455235+00:00"
---

# pi-superagent

## 出来ること

- READMEによると、リポジトリのissueおよびPRコメントでボットへのメンションを監視し、許可リストと `.pi/superagent.yml` のルールを確認する。対象ごとにworktreeとブランチを作成し、新しい `pi -p` セッションで処理する。変更をcommitした場合はブランチをpushしてPRを作成し、元のスレッドにリンクを返信する。通常のPiチャットからバックグラウンドsubagentを起動するモードもある。

## 目的・背景

- DeepSeekの `dsh-superagent-prototype` をPi向けに移植した、非公式のコミュニティ拡張。READMEは、許可された依頼やチームルールに基づいて動作し、人の注意を抑えつつ結果を返す設計方針を説明している。

## 依存関係

- READMEに記載された手順ではPi、Git、npmを使用する。GitHub監視と操作には `gh` を使う。READMEは各依存関係のバージョンや対応版を明記していない。

## 実行条件

- READMEにはOSの対応範囲や必要バージョンの記載がない。workerは承認プロンプトなしでOSユーザーとしてコマンドを実行し、tool_call guardはdenylistによる安全策でサンドボックスではないと説明されている。READMEは専用マシンまたはコンテナと専用GitHub botアカウントの使用、最初は `dryRun: true` と限定したallow listでの開始を勧めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `pi install git:github.com/aicodewith-team/pi-superagent`。利用対象リポジトリで `examples/superagent.yml` を `.pi/superagent.yml` にコピーしてPiを起動し、`/superagent start` を実行する。READMEはsubagentモードは設定ファイルなしで使えると説明している。

## 変更履歴

- 2026-12-24: 初回登録
