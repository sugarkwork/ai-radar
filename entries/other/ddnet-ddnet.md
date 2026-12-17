---
name: "DDNet"
genre: "other"
url: "https://github.com/ddnet/ddnet"
repo: "ddnet/ddnet"
license: "unknown"
stars: 874
language: "C++"
created: "2014-08-11"
updated: "2026-12-16"
forks: 771
open_issues: 1082
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 387722
archived: false
flags: ["unverified"]
risk_notes: "README抜粋ではライセンスの記載を確認できず、測定値もunknown。ライセンスは不明として扱う。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/dextune/status/2121860755121213571"]
fetched_at: "2026-12-17T23:26:15.873686+00:00"
---

# DDNet

## 出来ること

- READMEはDDNetを「Our own flavor of DDRace, a Teeworlds mod」と説明している。ゲームのバイナリ配布先としてDDNet公式サイトとSteamを案内し、開発者向けにクライアント／サーバーのビルド手順、コードブラウザー、ソースコード文書、ビルド・デバッグガイドへのリンクを掲載している。

## 目的・背景

- READMEによると、DDNetはTeeworlds modとして作られたDDRaceの独自版。開発者は外部ライブラリ込み／なしや履歴の有無を選んでリポジトリをcloneできる。

## 依存関係

- README記載のLinux/macOS依存関係はOS・パッケージマネージャー別。Debian/Ubuntuではbuild-essential、cargo、cmake、git、各種メディア／グラフィックスライブラリ、Python、Rustなどをaptで導入する例がある。WindowsではMSVC Build Tools、Python 3、Rustが必要で、Vulkanバックエンドを使う場合はVulkan SDKも必要。公式ビルド用の一部ライブラリはddnet-libs submoduleに含まれるが、READMEはローカル開発ではシステムのパッケージマネージャーを使うことを推奨し、opensslやvulkanなど同submoduleにない依存関係も挙げている。

## 実行条件

- READMEにはLinux/macOS向けのCMakeとNinjaによるビルド、WindowsではVisual Studio IDEまたはMSVC Build ToolsとCMake対応IDEを使う条件が記載されている。Rustは1.85.0以上が必要とされる場合があり、古いディストリビューション向けにrustup利用方法も案内されている。実際のビルド・実行は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux/macOSでは依存関係を用意してソースルートで `cmake -Bbuild -GNinja`、続けて `cmake --build build` を実行する。WindowsのVisual Studio CodeではCMake Toolsを使い、コマンドパレットから `CMake: Configure` を選んでVisual Studio kitを選択後、GUIからビルドする手順がREADMEにある。clone例は `git clone --depth 1 --recursive --shallow-submodules https://github.com/ddnet/ddnet`。

## 変更履歴

- 2026-12-17: 初回登録
