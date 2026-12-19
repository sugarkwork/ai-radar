---
name: "Claude Code Local"
genre: "coding-agent"
url: "https://github.com/nicedreamzapp/claude-code-local"
repo: "nicedreamzapp/claude-code-local"
license: "MIT"
stars: 3669
language: "Python"
created: "2026-03-26"
updated: "2026-12-19"
forks: 661
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 6419
archived: false
flags: ["unverified"]
risk_notes: "「約7倍速い」「何もマシンの外へ出ない」などはREADMEにある作者の説明で、独立検証は未確認。掲載手順の実用性・再現性も未確認。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/bkdgiffug/status/2122088251884269633"]
fetched_at: "2026-12-19T22:17:23.922191+00:00"
---

# Claude Code Local

## 出来ること

- Claude Codeからローカルモデルを使うためのPythonサーバーを提供する。READMEによると、MacではApple MLX、LinuxとWindowsではllama.cppを使い、Anthropic Messages API形式で応答する。また、直近のClaude Code会話をローカルまたは無料クラウドモデルで再開する`keepgoing`も含む。これらの機能説明は作者による記述。

## 目的・背景

- Claudeの使用上限に達したとき、同じプロジェクトと会話をローカルモデルで続けることを目的として作者が紹介している。READMEではQwen4 35B-A3Bなどのモデル比較も報告されているが、評価結果は作者側の実験として扱う。

## 依存関係

- READMEでは、Mac向けにMLX／mlx-lm、LinuxとWindows向けにllama.cppを挙げている。導入スクリプトはMacとLinux向けに記載されている。個別環境の追加依存関係は未確認。

## 実行条件

- READMEはMac、Linux、Windowsを対象としている。MacではApple SiliconとMLX、LinuxとWindowsではllama.cppを使うとの説明がある。対応OSごとの詳細なバージョン要件や必要メモリは、この確認に用いたREADME記載部分からは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のMac／Linux向け導入コマンドは`curl -fsSL https://raw.githubusercontent.com/nicedreamzapp/claude-code-local/main/install.sh | bash`。Windows向けにはPowerShellの1行コマンドがあると案内されているが、このREADME抜粋では具体的なコマンドを確認できない。Claude Codeの利用上限後は、Claude Codeを`exit`で終了し、同じターミナルで`keep going`と入力して会話をローカルモデルで続ける手順が説明されている。

## 変更履歴

- 2026-12-19: 初回登録
