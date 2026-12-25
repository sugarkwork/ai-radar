---
name: "Pi, but it compacts"
genre: "coding-agent"
url: "https://github.com/ISevenDev7/pi-but-it-compacts"
repo: "ISevenDev7/pi-but-it-compacts"
flags: ["unverified"]
risk_notes: "Astraでの性能比較は未実施とREADMEに明記されている。トークン削減率や費用削減効果は不明。"
stars: 1
forks: 0
open_issues: 0
size_kb: 51
language: "JavaScript"
created: "2026-12-13"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133457292523721176"]
fetched_at: "2026-12-25T06:42:13.714943+00:00"
---

# Pi, but it compacts

## 出来ること

- Piのコンテキストを管理する拡張。標準のAdaptiveモードはコンテキストの増加量に応じて要約の開始時点を調整する。任意のFreehandモードでは、モデルが選んだシェル出力やプレーンテキストの応答を要約・非表示・復元できる。元の出力はログに残るため、機密情報の削除には使えない。

## 目的・背景

- 長いコーディング作業でコンテキストが増える際の管理を目的とする。Microsoft ResearchのFreehandに着想を得た独立拡張。READMEによると、編集対象を特定のメッセージ本文に限定し、Piのセッションログと復旧機能を利用する。

## 依存関係

- Pi coding agentを使用する。Freehandモードのシェル操作にはPowerShellまたはBashを使用する。テストにはNode.js 22.19以降とnpmが案内されている。

## 実行条件

- 作者はPi 1.10.0でテストしたと記載。Windows向けにPowerShell、Git Bash・Linux・macOS・WSL向けにBashの実行例がある。両モードでPi標準の自動コンパクションを有効にしておく。Freehandはシェルが許可されていない場合、Adaptiveに戻る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、ルートで `pi -e ./adaptive-compact.ts` を実行する。Freehandを使う場合はWindowsで `pi -e ./adaptive-compact.ts --freehand --tools powershell`、Bash環境で `pi -e ./adaptive-compact.ts --freehand --tools bash` を実行する。継続利用には `pi install /path/to/pi-but-it-compacts` でローカルの拡張を登録できる。

## 変更履歴

- 2026-12-25: 初回登録
