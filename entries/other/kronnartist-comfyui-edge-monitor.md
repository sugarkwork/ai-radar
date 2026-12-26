---
name: "ComfyUI EDGE Monitor"
genre: "other"
url: "https://github.com/Kronnartist/ComfyUI-EDGE-Monitor"
repo: "Kronnartist/ComfyUI-EDGE-Monitor"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEではライセンスが確認できない。ダッシュボードのURLは取得済みREADMEで非公開情報として省略されており、手順の該当リンク先は確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 2
forks: 0
open_issues: 0
size_kb: 3886
language: "JavaScript"
created: "2026-12-13"
updated: "2026-12-13"
archived: false
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/toyxyz3/status/2132235731603222602"]
fetched_at: "2026-12-26T21:55:50.133124+00:00"
---

# ComfyUI EDGE Monitor

## 出来ること

- ComfyUIの生成状況を別画面で確認するダッシュボード。進捗・ETA、処理速度、セッション情報などを表示し、15種類のテーマを切り替えられる。READMEによると、ブラウザーまたはiCUEのiFrameウィジェットで同じWindows PC上から使う想定。画面例とデモにはシミュレーション値が使われている。

## 目的・背景

- メイン画面でワークフローを開いたまま、Corsair XENEON EDGE（2560 × 720）などの2画面目で生成状況を見る用途として説明されている。Corsair、ComfyUI、テーマ参照元との提携はないとREADMEに記載。

## 依存関係

- READMEのライブ利用手順ではNode.js 24以上と起動中のComfyUIを指定。カスタムComfyUIノード、アカウント、クラウドサービス、npm installは不要との記載。GPU表示は任意で、nvidia-smiが報告する最初のNVIDIA GPUを読む。自動起動にはWindows Script HostとPATH上のNode.jsが必要。

## 実行条件

- README記載のライブ手順はWindows向け。標準ポート8188と8000を自動確認し、COMFY_PORTとEDGE_PORTで変更できる。サーバーはIPv4 loopbackのみで待ち受けると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: ZIPを取得して展開し、Windowsで「Start EDGE.cmd」をダブルクリックしてコマンドウィンドウを開いたままにする。ダッシュボードを2画面目に移して全画面表示し、ComfyUIでワークフローを実行する。簡易デモは展開後にdemo.htmlを開く。カスタムポートでは展開フォルダーのPowerShellからCOMFY_PORT、EDGE_PORTを設定してnode server.cjsを実行する。

## 変更履歴

- 2026-12-26: 初回登録
