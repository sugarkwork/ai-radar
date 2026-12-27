---
name: "Pi Cache Optimizer"
genre: "coding-agent"
url: "https://github.com/jiangge/pi-cache-optimizer"
repo: "jiangge/pi-cache-optimizer"
license: "MIT"
stars: 135
language: "TypeScript"
created: "2026-05-14"
updated: "2026-12-24"
forks: 23
open_issues: 0
commits_30d: 37
commit_cadence: "daily"
commits_90d: 100
size_kb: 3119
archived: false
flags: ["unverified"]
risk_notes: "投稿文のpi-cache-optimizerに関する説明は途中までしか取得されておらず、投稿者が述べた効果や設定手順は確認できない。README記載のキャッシュ改善はprovider側の挙動に依存し、第三者proxyやrouterが利用状況を隠す、未対応パラメータを拒否する、複数の上流先へ振り分ける場合があるとREADMEに記載されている。個別環境での効果は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124759935502221528"]
fetched_at: "2026-12-27T10:06:55.799690+00:00"
---

# Pi Cache Optimizer

## 出来ること

- READMEによると、Piのskill一覧をグループ化したMarkdownに整え、skill名と説明を保持しながらXMLの外枠と重複パスを除去する。また、session overview由来の変動部分を取り除く。OpenAI Responses/Codexモデルにも適用されると説明されている。provider側のprompt cache hit率改善を目的とし、対応するPi組み込みtransportでは長期cache retentionを要求し、条件に合うopenai-completions proxy payloadにはsession単位のprompt_cache_key fallbackを追加する。cache統計のfooter表示、proxy互換性の警告、診断や設定修復コマンドも備える。

## 目的・背景

- Piのprompt内容を安定させ、provider側のKV/prompt cache hit率を改善するための拡張。READMEはキャッシュがprovider側の機能でbest-effortと説明し、第三者proxyやrouter extensionの対応状況によって利用状況の把握やcache効果が変わり得るとしている。

## 依存関係

- README記載の導入コマンドは `pi install npm:pi-cache-optimizer`。旧パッケージからの移行時は旧版を削除して新パッケージを導入する。Piのextension hooks、公式Pi package types、`getAgentDir()`、prompt optionsを利用する。

## 実行条件

- Pi 0.82以上が必要で、Pi 1.11.0で検証したとREADMEに記載。Pi 0.99以上ではnative virtual model対応などが有効になり、それ未満では従来の挙動を保つ。開発基準はNode.js 22.19.0以上。導入・更新・削除後はPiで `/reload` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pi上で `pi install npm:pi-cache-optimizer` を実行し、完了後に `/reload`。状態確認には `/cache-optimizer doctor`、統計確認には `/cache-optimizer stats` を利用できる。README記載のコマンドと手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-27: 初回登録
