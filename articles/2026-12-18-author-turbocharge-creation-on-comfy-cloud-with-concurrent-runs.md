---
name: "Turbocharge creation on Comfy Cloud with concurrent runs"
genre: "article"
url: "https://blog.comfy.org/p/turbocharge-creation-on-comfy-cloud"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ahab_developer/status/2134152108861714605"]
fetched_at: "2026-12-22T22:22:15.002492+00:00"
---

# Turbocharge creation on Comfy Cloud with concurrent runs

## テーマ

- Comfy Cloud で複数の workflow job を並行実行する機能と、プラン別の同時実行上限。

## 著者の主張

- 記事によると、Creator は同時に3件、Pro は5件、Team は25件を実行でき、Team の25件は workspace 全体で共有される。通常どおりジョブを送信すればよく、上限を超えたジョブは空き枠ができるまでキューで待機し、待機中は課金されないと説明している。GPU workflow、partner-node workflow、API、MCP、canvas から開始したジョブは同じ上限を共有するという。著者は、複数の案や設定を同時に試せること、長い生成中も作業を続けられることなどを利点として挙げている。

## 裏取り・注意点

- 記事は Comfy Blog に掲載されたプラン上限と機能説明の出典。記事では並列実行は Comfy Cloud のみで、ローカル ComfyUI の partner job 並列対応は今後の予定とされている。また、partner provider 側の rate limit によって、Cloud 側に空き枠があっても待ちが発生する場合があると記載。実際のアカウントでの挙動はこの確認では検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Comfy Blog「Turbocharge creation on Comfy Cloud with concurrent runs」

## 変更履歴

- 2026-12-22: 初回登録
