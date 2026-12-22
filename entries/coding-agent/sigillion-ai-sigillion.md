---
name: "Sigillion"
genre: "coding-agent"
url: "https://github.com/Sigillion-AI/sigillion"
repo: "Sigillion-AI/sigillion"
flags: ["unverified"]
risk_notes: "READMEによると個人の非商用利用は無料だが、会社・組織内または有償業務での利用には書面による許可が必要。オープンソースではなく、全権利はSteddy Nova SRLに留保されている。実用上の効果や再現性は独立確認していない。 GitHub APIでライセンスを確認できていません。"
stars: 36
forks: 8
open_issues: 26
size_kb: 144
language: "unknown"
created: "2026-10-12"
updated: "2026-11-22"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 21
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122254503424504097"]
fetched_at: "2026-12-21T19:54:02.607387+00:00"
---

# Sigillion

## 出来ること

- 公式READMEでは、Claude CodeとCursorのセッションを記録し、短い要約をセッション開始時に提示し、必要な履歴を検索・再読込するツールと説明されている。両エージェントは同じローカルストアを使い、互いのセッションを参照できるという。READMEの説明であり、効果は独立検証していない。

## 目的・背景

- エージェントと利用者の作業記録をローカルに保持し、圧縮した要約から過去の作業内容を参照できるようにすることを掲げている。記録を改変されていないか検査できるとも説明している。

## 依存関係

- README記載の導入方法はpipx経由。Python 3.10〜3.14が必要で、Claude Code 2.1.287以降、またはCursorを利用する。

## 実行条件

- READMEによると、WindowsまたはLinuxのx86_64、あるいはmacOS 11以降のApple silicon（M1以降）に対応。Intel Mac、Windows ARM、ARM Linux、Alpine Linuxは対象外と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: pipxを導入して新しいターミナルを開き、`pipx install --include-deps sigillion` を実行。その後、Claude Code向けは `sigillion install`、Cursor向けは `sigillion install cursor` を実行する。Cursorで導入した場合は一度再起動する。

## 変更履歴

- 2026-12-22: 初回登録
