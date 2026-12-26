---
name: "RA2 VM"
genre: "other"
url: "https://github.com/ra2-games/ra2"
repo: "ra2-games/ra2"
license: "GPL-3.0"
stars: 329
language: "TypeScript"
created: "2026-09-12"
updated: "2026-10-20"
forks: 54
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 3467
archived: false
flags: ["unverified"]
risk_notes: "READMEではAlphaとされ、ゲームの起動・性能やマルチプレイの独立検証は未確認。ゲーム素材は利用者が適法に所有するものを読み込む案内だが、素材自体の利用条件はこのREADMEだけでは確認できない。Mental Omega 3.3.6の対応は実験的と記載。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ruyi3699/status/2123828216414515695"]
fetched_at: "2026-12-26T03:35:27.180725+00:00"
---

# RA2 VM

## 出来ること

- READMEによると、Red Alert 2とYuri's Revengeをブラウザー上で起動できる。利用者が用意したゲーム素材を読み込み、スカーミッシュ、セーブデータ、マップパッケージを利用できる。WebSocket Relay経由のマルチプレイにも対応すると説明されている。Mental Omega 3.3.6は実験的対応。

## 目的・背景

- READMEは、Windowsを起動せずに元のゲーム実行ファイルをブラウザーで動かすプロジェクトとして説明している。EAは本製品を支持・サポートしていないと明記されている。

## 依存関係

- READMEはv86、カスタムファームウェア、Win32/DirectX互換レイヤーを実行基盤として挙げている。Mental Omega 3.3.6では同梱のSyringe/Aresランチャーを使用すると説明。

## 実行条件

- READMEの手順では、適法に所有するゲーム素材をアーカイブまたはゲームフォルダーから読み込み、RA2またはYRを選んで起動する。マルチプレイには参加者間で到達可能な同一のRelayアドレスとルームパス、同じゲーム版・MOD・マップが必要。静的フロントエンドビルドにはRelayサーバーは含まれない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: オンラインページを開き、Load resourcesからSelect filesまたはSelect folderでゲーム素材を読み込む。RA2またはYRを選び、Launch gameを押す。ゲーム内でSingle Player → Skirmishを開いてマップなどを選ぶ。

## 変更履歴

- 2026-12-26: 初回登録
