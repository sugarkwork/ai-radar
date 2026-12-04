---
name: "USB-Uncensored-LLM"
genre: "model-serving"
url: "https://github.com/techjarves/USB-Uncensored-LLM"
repo: "techjarves/USB-Uncensored-LLM"
license: "unknown"
stars: 2135
language: "HTML"
created: "2026-04-14"
updated: "2026-11-14"
forks: 534
open_issues: 37
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 102
archived: true
flags: ["unverified"]
risk_notes: "READMEによると本リポジトリは非推奨で、開発・機能追加・修正はUncensored-Local-Studioへ移行済み。ライセンスはGitHub APIでunknown。モデルの性能・安全性に関するREADME上の評価は独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/diamai_/status/2126992872054599775"]
fetched_at: "2026-11-30T02:36:06.690684+00:00"
---

# USB-Uncensored-LLM

## 出来ること

- READMEでは、USBまたはローカルディスク上にモデルと実行環境を置き、Windows、macOS、LinuxでローカルLLMを起動する構成を説明している。AndroidではTermuxを使う手順も記載。モデルは共有フォルダに配置し、同一Wi-Fi上のスマートフォンやタブレットからUIにアクセスできるとしている。これらはREADME記載の説明で、独立した動作確認はしていない。

## 目的・背景

- READMEは、モデルを一度ダウンロードして複数のPC間で持ち運び、複雑なインストールなしでローカル実行する環境として説明している。README冒頭で本リポジトリを非推奨とし、開発・機能追加・修正の移行先としてUncensored-Local-Studioを案内している。

## 依存関係

- READMEによると、実行エンジンにはカスタムビルドのOllamaを使い、Python HTTPサーバーでUIを提供する。Windows、macOS、Linux用の実行バイナリとポータブルPythonを同梱すると記載。Android手順はTermuxが必要。

## 実行条件

- README記載の要件は、USB 3.0以降のドライブまたはSSD、空き容量最低8 GB（推奨16 GB）、2B/4Bモデル向けにRAM 8 GB以上、9B/12Bモデル向けに16 GB。AndroidではARM64端末、Termux、RAM 6 GB以上（推奨8 GB以上）が必要とされる。初期セットアップではエンジンとモデルのダウンロードにネット接続が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、利用OSのフォルダでinstallスクリプトを実行し、モデルを選択またはShared/modelsへGGUFファイルを配置する。その後、同じOSフォルダのstartスクリプトを実行する。WindowsはWindows/install.batとWindows/start-fast-chat.bat、macOSはMac/install.commandとMac/start.command、Linuxはbash Linux/install.shとbash Linux/start.sh、AndroidはTermuxでbash Android/install.shとbash Android/start.shを使う。

## 変更履歴

- 2026-12-04: 初回登録
