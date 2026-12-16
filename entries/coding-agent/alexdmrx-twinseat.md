---
name: "Twinseat"
genre: "coding-agent"
url: "https://github.com/alexdmrx/twinseat"
repo: "alexdmrx/twinseat"
license: "MIT"
stars: 3
language: "TypeScript"
created: "2026-11-09"
updated: "2026-12-01"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 15
size_kb: 788
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、LinuxはCIで確認されているがLinuxデスクトップでは未試行。アカウントC〜Jも実サインインでのエンドツーエンド確認は未実施。記事中の機能・検証状況はREADME記載であり、独立した実機確認ではない。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/RoundtableSpace/status/2121743731267391619"]
fetched_at: "2026-12-16T15:44:54.764891+00:00"
---

# Twinseat

## 出来ること

- READMEでは、VS Codeの各ウィンドウを別々のClaude Codeアカウントで動かし、プロジェクト設定で使うアカウントを固定できると説明している。アカウントごとの5時間・週間使用量とリセット時刻をパネルに表示し、会話を別アカウントへ履歴付きで移動する機能も記載されている。使用量はプール・移転されず、アカウントの切替は自動では行わない。

## 目的・背景

- READMEによると、Claude CodeではVS Codeの各ウィンドウが同じアカウントにサインインするため、仕事用・個人用などのアカウントを分けて作業しにくい。Twinseatはアカウントをウィンドウやプロジェクトに対応付けることを目的としている。

## 依存関係

- README記載の要件は、VS Code 1.94以降、AnthropicのClaude Code拡張、Claude Codeを利用できるClaudeアカウント2つ以上（最大10）です。システム要件はmacOSまたはLinux。

## 実行条件

- READMEではmacOSとLinuxを対象としている。LinuxはCIでカバーされているが、Linuxデスクトップでの試用は未実施と記載。Cursor、Windsurf、VSCodium向け配布は案内されているものの、これらのエディターでは未試行。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに記載された手順：1) Twinseatをインストールする。2) パネルの2つのアカウントカードでSign inを押す。各アカウントについて端末で`claude auth login`を実行する。3) パネルでEnableを押すか、ウィンドウを再読み込みする。続けてカードのRenameで名前を設定し、プロジェクトで「Twinseat: Pin this project to the current account」を実行すると、そのプロジェクトにアカウントを固定できる。

## 変更履歴

- 2026-12-16: 初回登録
