---
name: "Codixel"
genre: "coding-agent"
url: "https://github.com/mankidev/codixel"
repo: "mankidev/codixel"
stars: 553
forks: 34
open_issues: 0
size_kb: 71238
language: "JavaScript"
created: "2026-10-31"
updated: "2026-11-02"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 71
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2123378351846887799"]
fetched_at: "2026-12-25T02:51:35.426436+00:00"
---

# Codixel

## 出来ること

- Claude Code向けのピクセルアート制作Skill。ゲーム用スプライト、キャラクター、アニメーション、火・煙・ビームなどのエフェクトの制作手順を収録する。色の境界だけにディザを使う方法、色相シフト、輪郭線とリムライトの扱いも説明している。

## 目的・背景

- 参照画像を使い、コードで形を組み立てて段階ごとに確認する制作方法を案内する。READMEでは、参照画像の利用許諾を確認し、各工程の結果を目視して修正することを推奨している。掲載例は作者の提示した作例。

## 依存関係

- Claude Codeと、READMEの導入手順で使用するGit。その他の依存パッケージやバージョン要件はREADMEに明記されていない。

## 実行条件

- READMEでは ~/.claude/skills/codixel にcloneし、Claude Codeを次に起動した際に読み込ませる。OS別の要件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/mankidev/codixel ~/.claude/skills/codixel` を実行する。
2. Claude Codeを起動し、ピクセルアート制作を依頼する。
3. 利用許諾のある参照画像からコードで形を組み立て、必要に応じて骨を設定し、ピクセル化する。
4. 各フレームを確認し、シーンに配置して周囲と比較する。単一画像の例ではピクセル化を先に行い、その後に骨を追加する。

## 変更履歴

- 2026-12-25: 初回登録
