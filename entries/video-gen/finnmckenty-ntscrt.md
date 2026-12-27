---
name: "NTSCRT"
genre: "video-gen"
url: "https://github.com/finnmckenty/NTSCRT"
repo: "finnmckenty/NTSCRT"
license: "GPL-3.0"
stars: 939
language: "Swift"
created: "2026-07-18"
updated: "2026-12-26"
forks: 54
open_issues: 8
commits_30d: 26
commit_cadence: "daily"
commits_90d: 100
size_kb: 52040
archived: false
flags: ["unverified"]
risk_notes: "投稿はMITライセンスと記載していますが、取得済みのGitHub API情報はGPL-3.0です。README本文にはライセンスの記載がないため、ライセンスファイルを含む対象版の一次資料で確認してください。Windows版はREADMEでpreviewとされ、ProRes exportには非対応です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2124808928651583503"]
fetched_at: "2026-12-27T10:41:37.857319+00:00"
---

# NTSCRT

## 出来ること

- 画像や動画を、デジタルカメラ由来の圧縮、NTSC信号、VHS/VCR、TVのグリッチ、CRTシェーダーの順に処理できます。READMEにはWebカメラやMiniDV風のデジタル映像、NTSCのノイズや色にじみ、VHSテープやデッキ、7種類のRetroArch CRTシェーダーが説明されています。MCPサーバーを内蔵し、Claude Desktop、Claude Code、CursorなどのMCPクライアントから設定・プレビュー・レンダリングを行えると作者は説明しています。効果の再現性や実機での動作は独立検証していません。

## 目的・背景

- 実機の映像機器を通したようなアナログ映像表現を、各処理段階の設定を調整して作るためのアプリです。READMEは各段階を個別にシミュレーションし、組み合わせる設計だと説明しています。

## 依存関係

- READMEで明記されている関連実装は、NTSC処理のntsc-rsとCRTシェーダー処理のlibrashaderです。MCP連携にはMCPクライアントが必要です。その他の依存関係は取得済みREADME本文から確認できません。

## 実行条件

- macOS 14以降。Universal BinaryでApple SiliconとIntelに対応するとREADMEにありますが、作者はApple Siliconでビルド・テストし、Intelでは未テストとしています。Windowsはpreview版で、64-bit Windows 10または11、DirectX 12またはVulkan対応のGPUと現行ドライバーが必要です。メモリは8 GB以上推奨。Windows版はProRes exportを除くMac版の機能を備えるとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからMac用DMGまたはWindows用ZIPを取得します。MacはDMGを開いてNTSCRTをApplicationsへドラッグ、WindowsはZIPを展開してntscrt.exeを起動します。アプリで画像・動画を開くかSourceパネルへドロップし、サイドバーで処理を調整して書き出します。Claude等と連携する場合はMacの「NTSCRT > Connect to Claude…」またはWindowsの「Help > Connect to Claude…」を使います。

## 変更履歴

- 2026-12-27: 初回登録
