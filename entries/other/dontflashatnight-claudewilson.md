---
name: "ClaudeWilson"
genre: "other"
url: "https://github.com/dontflashatnight/ClaudeWilson"
repo: "dontflashatnight/ClaudeWilson"
license: "unknown"
stars: 323
language: "Java"
created: "2026-11-12"
updated: "2026-12-27"
forks: 154
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 70
size_kb: 30581
archived: false
flags: ["unverified"]
risk_notes: "環境対齐、検知、遮断、復元などの効果はREADMEにある作者の説明で、独立した実機検証は未確認。リポジトリのライセンスは取得済み情報で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2131375494650376605"]
fetched_at: "2026-12-27T16:53:45.035276+00:00"
---

# ClaudeWilson

## 出来ること

- 作者は、Claude（Duetを含む）とChatGPT向けに、Android端末の環境情報を観測し、地域設定をまとめて切り替えて元に戻すツールと説明している。READMEでは時区、言語、SIM情報、端末属性、位置情報、VPN・DNS・IPv6などの表示や設定を挙げている。またrootまたはShizukuを使う操作、rootとZygisk・Vectorを使うプロセス内注入について説明がある。

## 目的・背景

- READMEによると、対象アプリが読む複数の環境情報が互いに矛盾する状況を観測し、地域ごとに整合する値を設定して、不要になったら保存したbaselineへ戻すことを目的としている。作者は本アプリをオフライン動作・可逆と説明している。

## 依存関係

- README記載の準備物は、Android 13–17、ClaudeまたはChatGPTのインストール、root（KernelSU・Magisk・APatchのいずれか）またはShizuku。プロセス内注入にはroot、Zygisk、Vector 2.xおよびLSPosed/Xposed系モジュール管理環境が必要とされる。ShizukuではSIM情報や端末属性の変更、Vector注入などに制限があるとREADMEに記載。

## 実行条件

- READMEはAndroid API 33–37を対象としている。rootとShizukuで利用可能な機能が異なる。地域設定を対象プロセス内で反映する場合は対象アプリを最近使ったアプリ一覧から終了して再起動する手順が示されている。通常の地域切替には端末再起動不要と作者は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：APKをインストールし、rootまたはShizukuの権限を付与する。プロセス内注入を使う場合はVectorを有効化してClaude/ChatGPTをscopeに追加する。アプリで対象を選び、まず現在値を確認してから地域を選択する。対象プロセス内への反映が必要なら対象アプリを終了して再起動する。解除時は地域行の「✕」を押して復元完了を待つ。

## 変更履歴

- 2026-12-27: 初回登録
