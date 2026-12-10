---
name: "Fred TV (formerly Open TV)"
genre: "other"
url: "https://github.com/Fredolx/open-tv"
repo: "Fredolx/open-tv"
license: "GPL-2.0"
stars: 4216
language: "Rust"
created: "2022-03-13"
updated: "2026-06-14"
forks: 265
open_issues: 117
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 28398
archived: false
flags: ["unverified"]
risk_notes: "READMEはmacOSや複数のLinux環境でmpv・ffmpeg・yt-dlpが必要と説明し、Windowsビルドにはmpv同梱と記載している。Flatpak on Linuxは前提条件をスキップできるとしているが、各配布版の実用性や記載機能の動作は独立確認していない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/ruyi3699/status/2121168692532941110"]
fetched_at: "2026-12-10T13:29:40.762974+00:00"
---

# Fred TV (formerly Open TV)

## 出来ること

- 公式READMEには、M3Uファイル・M3Uリンク・Xtreamからのチャンネル読み込み、視聴中の録画、複数のIPTVソース管理、チャンネル検索・お気に入り登録、カスタムチャンネルの作成・共有、他の端末や友人への再配信が記載されている。TVリモコンでのUI操作にも対応すると説明されている。READMEは「非常に低いRAM使用量」「高速」「即時検索」とも述べているが、これらは作者側の説明であり、独立計測ではない。

## 目的・背景

- READMEはFred TVをIPTV視聴用の独立したオープンソースプロジェクトと説明し、以前のOpen TVから全面的に書き直したとしている。作者は、過去2年間一人で無償で開発・保守してきたと述べている。

## 依存関係

- READMEによると、macOSと通常のLinux環境ではmpv、ffmpeg、yt-dlpが必要。macOSではBrewまたはMacPorts、Fedoraではrpmfusionの利用を案内し、Debian系やLTSディストリビューションではyt-dlpのバックポートを推奨している。Flatpak版LinuxとWindowsは前提条件の説明をスキップでき、Windowsの.msiにはmpvが含まれると記載されている。

## 実行条件

- READMEはMicrosoft Store、Flathub、AUR、Apple App Store、Google Playへの配布リンクを掲示している。Dockerでの導入手順も掲載し、NVIDIA GPU向けとIntel・AMD向けで異なるコマンドを示している。Linuxで通常インストールする場合はReleasesまたはFlatpakを推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OSに合ったREADME掲載の配布先（Windows、Flatpak、AUR、Apple App Store、Google Play）から導入する。macOSや通常のLinux環境で必要な場合は、README記載のパッケージマネージャーでmpv・ffmpeg・yt-dlpをインストールする。チャンネルの読み込みにはM3Uファイル／リンクまたはXtreamを利用できるとREADMEに記載されている。

## 変更履歴

- 2026-12-10: 初回登録
