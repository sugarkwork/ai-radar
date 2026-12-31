---
name: "8-bit cutaway: a free skill for Claude Code"
genre: "coding-agent"
url: "https://github.com/MahmoudEidarous/8bit-cutaway-skill"
repo: "MahmoudEidarous/8bit-cutaway-skill"
license: "unknown"
stars: 3
language: "C++"
created: "2026-12-26"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1885
archived: false
flags: ["unverified"]
risk_notes: "READMEの動作確認記載は作者によるもので、独立検証ではない。記載されたテスト環境はMac。Claude Codeは有料プランが必要とREADMEにある。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138319202637242671"]
fetched_at: "2026-12-31T03:56:53.814572+00:00"
---

# 8-bit cutaway: a free skill for Claude Code

## 出来ること

- READMEによると、Claude Code向けのスキルで、短い指示から8-bitのカットアウェイ動画を作成する。描画はコードで行い、個別ショットの確認や修正指示ができるという機能の詳細は、元投稿に記載されている。

## 目的・背景

- 物体の内部を見せる8-bit風動画を、画像・動画生成モデルや編集ソフトを使わずにコードで描くことをREADMEは説明している。

## 依存関係

- README記載: Claude Code（有料プラン）、ffmpeg、C++コンパイラ。音声にはPythonとnumpyが必要。

## 実行条件

- READMEはMacでテストしたと記載。グラフィックカードは不要との説明がある。ほかのOSでの対応状況はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubのCodeからDownload ZIPで取得し、`8bit-cutaway`フォルダをプロジェクト内の`.claude/skills/`に置く。Claude Codeでプロジェクトを開き、例として`Make an 8-bit video: inside a soda can`と入力する。

## 変更履歴

- 2026-12-31: 初回登録
