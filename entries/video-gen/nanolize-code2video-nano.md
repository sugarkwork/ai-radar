---
name: "code2video-nano"
genre: "video-gen"
url: "https://github.com/nanolize/code2video-nano"
flags: ["unverified"]
risk_notes: "READMEでは完全なレンダリングは未検証。投稿の68.7%のトークン削減率はREADMEに記載がなく、実験記録も削除されているため確認できない。Nano Skills本体の配布、対応エージェント、ライセンスは添付READMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "nanolize/code2video-nano"
stars: 71
forks: 13
open_issues: 0
size_kb: 2173
language: "HTML"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136088157636428059"]
fetched_at: "2026-12-25T02:08:00.024619+00:00"
---

# code2video-nano

## 出来ること

- 制作指示とレンダリングソースを比較できる。オフラインブラウザーで各版を閲覧でき、Blender Cycles、Three.js＋WebGL、ModernGL＋GLSL、C++17レイトレーサーの作例がある。

## 目的・背景

- Nano Skills使用版とベースラインのコードを比較するための公開資料。21プロジェクトに23組46版を収録。Abyssal BloomとCyber Harbor Bridgeには各2組の比較がある。

## 依存関係

- レンダラーに応じてFFmpeg、FFprobe、Python、GPUのEGL対応、Blender、Node.js、Chromiumなどが必要。各版のrender.shで確認する。

## 実行条件

- 必要なツールをPATHに配置する。対応スクリプトではPY、BLENDER、NODE_PATH、THREE_DIR、CHROMIUM_EXECでローカルのパスを指定できる。計算クラスタでは自身に割り当てられた計算資源内で実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得後、index.htmlを開く。対象のPROMPT.mdとrender.shを確認する。READMEの例ではリポジトリ直下から `cd lantern-pavilion/no-skill`、`bash render.sh` の順に実行する。使用版はwith-skill/を選ぶ。

## 変更履歴

- 2026-12-25: 初回登録
