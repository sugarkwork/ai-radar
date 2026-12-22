---
name: "ShapeCraft"
genre: "other"
url: "https://github.com/jackharvest/shapecraft"
repo: "jackharvest/shapecraft"
license: "Apache-2.0"
stars: 234
language: "Rust"
created: "2026-11-03"
updated: "2026-12-22"
forks: 22
open_issues: 20
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 36267
archived: false
flags: ["unverified"]
risk_notes: "READMEではalpha版と明記されている。配布物の署名について、READMEは有料証明書で署名されていないと説明している。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135022857822593252"]
fetched_at: "2026-12-22T07:25:01.166851+00:00"
---

# ShapeCraft

## 出来ること

- READMEによると、スケッチ、押し出し、フィレットを中心に3Dモデルを作成し、STEP、IGES、Parasolid XT、STL、3MF、OBJ、`.shapr`を開いて保存できる。SolidWorks、NX、Solid Edgeの部品やJTを開き、DXF・SVGをスケッチとして読み込める。CLI、JSON制御チャンネル、内蔵MCPサーバーからコマンドを実行する方法も掲載されている。これらはREADMEに記載された機能で、独立した動作確認結果ではない。

## 目的・背景

- READMEは、3Dプリント部品や電子機器の筐体などを作るための3Dモデラーとして紹介している。アカウント、クラウド、サブスクリプション不要との説明もREADME上の記載。

## 依存関係

- READMEのCLI例では、MCPサーバーをstdioで起動する方法と、起動済みアプリの制御ポートへ接続して操作する方法が示されている。外部のAIサービスを使うプラグインについては、利用者自身のOpenRouter、OpenAI、Geminiアカウント、またはローカルComfyUIを使うと説明されている。通常のCAD利用に必要な依存関係の詳細は、添付READMEの範囲では確認できない。

## 実行条件

- README記載のデスクトップ配布対象はmacOS（Apple siliconまたはIntel）、Windows x64、Linux x86_64。iPhone・iPad向けIPAのサイドロード手順と、Android 8.0以降向けAPKの説明もある。READMEはalpha版として案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから利用環境向けビルドを入手する。2. 初回起動時はOSの警告に応じ、macOSは「Open Anyway」、Windowsは「More info」から「Run anyway」、LinuxはAppImageに実行権限を付けて起動する。3. CLI操作では `shapecraft-cli commands` でコマンドを確認し、例として `shapecraft-cli mcp` でstdioのMCPサーバーを起動する。起動中のアプリを操作する場合は、READMEの例に従い `shapecraft --control 47811` と `shapecraft-cli mcp --connect 47811` を使う。手順は公式READMEの記述であり、実機での再現確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録
