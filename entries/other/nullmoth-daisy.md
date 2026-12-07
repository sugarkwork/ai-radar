---
name: "DAISY"
genre: "other"
url: "https://github.com/nullmoth/daisy"
repo: "nullmoth/daisy"
license: "unknown"
stars: 927
language: "C"
created: "2026-11-28"
updated: "2026-12-03"
forks: 50
open_issues: 42
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5023
archived: false
flags: ["unverified"]
risk_notes: "変換後の各種アプリ・プラグインの動作や互換性は独立に検証していない。対応範囲と効果は公式READMEの説明であり、実用性・再現性は未確認。リポジトリのLICENSEはPolyForm Noncommercial 1.0.0とREADMEに記載されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/realfxw/status/2129380310307778875"]
fetched_at: "2026-12-07T01:40:58.556501+00:00"
---

# DAISY

## 出来ること

- 公式READMEは、Windowsの64-bitおよび32-bitプログラムと、現行macOSで開けない32-bit Macアプリを、コードを事前に書き換えてMacアプリにすると説明している。Windows側の機能として、64-bitではDirect3D 9/11/12、DirectSound、XAudio2、XInput、Win32ウィンドウとコントロールを、32-bitではDirect3D 9、DirectDraw、OpenGL、DirectSound、XAudio2、Windowsメニュー・ダイアログ・ツールバーを列挙。Steam自体のみで保護されたゲーム、SDL/Cocoa/Carbonアプリ、Windows VST 2および32-bit Mac VST 2からのプラグイン変換も対象としている。カーネルアンチチート、暗号化DRM、.NET、Mono製Unityゲームは非対応とし、IL2CPP製Unityゲームは対応と記載。LuaJIT利用アプリは動くが、重いLuaコードはWindowsより遅い場合があると説明している。これらはREADMEの記述であり、個別アプリでの動作確認を示すものではない。

## 目的・背景

- 公式READMEによると、仮想マシンやエミュレーターで実行するのではなく、プログラムのコードを事前に書き換え、必要なWindows側機能を実装するMacランタイムとリンクして通常のMacアプリを作る。

## 依存関係

- 配布アプリのビルドには、README記載の環境変数経由でPython/capstone関連ファイル、シェーダーツール、Microsoft Visual C++ランタイムDLLを指定する。リポジトリから変換ツールを直接動かす場合はPython 3.12以降とcapstoneが必要。

## 実行条件

- macOS 13以降が必要。変換先は実行したMacに応じたアーキテクチャとなり、DAISY_ARCHでx86_64、arm64、universalを指定できる。音声プラグインはIntel向けに構築され、Apple siliconではRosetta経由で動くとREADMEに記載。SteamゲームにはMac版Steamへのサインインと所有権が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、ReleasesからDAISY.zipを取得して展開し、DAISYをApplicationsへ移動する。初回起動時は署名されていないため、システム設定の「プライバシーとセキュリティ」から「このまま開く」を許可する。求められた場合はApple command line developer toolsをインストールする。ゲーム/プログラムのフォルダー、zip、dmg、Windowsインストーラー、単一の.exe、音声プラグイン等をDAISYのウィンドウへドロップして変換する。SteamゲームはWindows版のフォルダーを別途用意する。

## 変更履歴

- 2026-12-07: 初回登録
