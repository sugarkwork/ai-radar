---
name: "Sparkguard"
genre: "coding-agent"
url: "https://github.com/ReARCLabs/sparkguard"
repo: "ReARCLabs/sparkguard"
license: "MIT"
stars: 3
language: "JavaScript"
created: "2026-10-26"
updated: "2026-11-04"
forks: 3
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 31
size_kb: 1300
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された対応・性能値・テスト結果は作者の説明であり、独立検証は未確認。README本文は提示された範囲で確認できたが、末尾まで含む全内容は未提示。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138892988046873027"]
fetched_at: "2027-01-01T12:19:01.825415+00:00"
---

# Sparkguard

## 出来ること

- Muse Codeのプラグインとして、ユーザーが自然文で伝えた規則を保存し、後のファイル書き込み・シェルコマンド・MCP呼び出しを規則に照らして判定する。完全一致はローカルで拒否し、可能性のある一致はMuse Sparkの審査に回すとREADMEは説明している。許可された書き込み前にファイルをスナップショットし、`/undo` または `sparkguard undo` で復元する機能も記載されている。

## 目的・背景

- 作者は、コーディングエージェントが以前に伝えた禁止事項を後のセッションで破る問題と、Muse Codeの巻き戻しが会話履歴のみを扱いワークスペースのファイルを復元しない点を理由として挙げている。

## 依存関係

- Node.js 18以上、Muse Codeが必要。ルール抽出と曖昧一致の審査にはMeta Model APIキーを使用する。キーがない場合も、READMEによればヒューリスティック抽出による完全一致のパス・コマンド規則は動作する。Bilincミラーは任意。

## 実行条件

- READMEではMuse Code 1.4.13でテストしたと記載。プラグインのフックは新しいMuse Codeセッションの開始時に読み込まれる。APIキーは `~/.config/sparkguard/meta.key` に保存する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/ReARCLabs/sparkguard` の後、`muse plugins install ./sparkguard --scope user` を実行する。続けて `muse plugins approve sparkguard` でサードパーティーフックを確認・承認し、必要ならMeta Model APIキーを設定してMuse Codeの新しいセッションを開始する。

## 変更履歴

- 2027-01-01: 初回登録
