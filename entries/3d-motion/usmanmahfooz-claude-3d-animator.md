---
name: "Claude 3D Animator"
genre: "3d-motion"
url: "https://github.com/usmanmahfooz/claude-3d-animator"
repo: "usmanmahfooz/claude-3d-animator"
license: "unknown"
stars: 47
language: "C++"
created: "2026-12-16"
updated: "2026-12-29"
forks: 11
open_issues: 0
commits_30d: 48
commit_cadence: "daily"
commits_90d: 48
size_kb: 476485
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明と手順を根拠にした登録。作者の記述にある成果・品質は独立に検証されていない。リポジトリのライセンス表示はMITだが、配布ZIPに含まれる各素材の利用条件はこのREADME抜粋だけでは確定できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2138992662329880871"]
fetched_at: "2027-01-01T17:52:50.919938+00:00"
---

# Claude 3D Animator

## 出来ること

- READMEでは、ClaudeとC++20を使った3Dアニメーション制作環境として説明されている。3D映像、製品ビジュアライゼーション、モーショングラフィックス、短尺動画の制作を想定し、カメラ演出、素材・影・反射・ブルーム、3Dタイトル、音声に同期したカット、プレビュー描画を挙げている。CPUベースの描画とFFmpegによる並列レンダリングを記載。Blenderや専用GPUは不要とREADMEにある。

## 目的・背景

- ClaudeにC++で編集可能な3Dアニメーション制作を行わせるためのスキルとソースを提供する。READMEでは、30種の組み込みスタイルに加え、検索可能な630種のスタイルレシピを収録すると説明している。

## 依存関係

- README記載の基本要件はC++20コンパイラ（g++ 11以降またはclang++）とFFmpeg。音楽・テキスト素材の生成にはPython 3とnumpy、soundfile、Pillowが必要とされる。HyperFrames HTMLオーバーレイを使う場合のみNode.js 22.19以降が任意要件。

## 実行条件

- READMEにはmacOS、Linux、Windows向けのスキル配置手順がある。WindowsはPowerShellで配置する。Claude.aiまたはClaudeデスクトップアプリへのZIPアップロード手順も記載。C++シーンのビルド・描画にはC++20コンパイラとFFmpegが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、リポジトリの v0.2.0 スキルZIPを取得して展開し、`3d-animator/` をClaude Codeの `~/.claude/skills/` にコピーする（Windowsは `$HOME\.claude\skills`）。次にインストール済みスキルのC++アニメーション・クイックスタートに従ってシーンをコンパイルし、短いMP4を描画する。スタイルカタログは `cd 3d-animator` 後、`python3 scripts/style_catalog.py find neon rain reflections`、`show 503`、`install`、`extract 503 ./study-503` で検索・取得できるとREADMEに記載。

## 変更履歴

- 2027-01-01: 初回登録
