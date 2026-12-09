---
name: "OpenTESArena"
genre: "other"
url: "https://github.com/afritz1/OpenTESArena"
repo: "afritz1/OpenTESArena"
license: "MIT"
stars: 1473
language: "C++"
created: "2016-01-29"
updated: "2026-12-09"
forks: 94
open_issues: 19
commits_30d: 65
commit_cadence: "daily"
commits_90d: 100
size_kb: 23156
archived: false
flags: ["unverified"]
risk_notes: "公式READMEの記載に基づくナレッジ記事。実用性や手順の再現性は独立確認していない。ゲーム本編のアセットは配布されず、別途入手が必要。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/dextune/status/2121098479430688961"]
fetched_at: "2026-12-09T22:42:07.125279+00:00"
---

# OpenTESArena

## 出来ること

- READMEによると、敵との戦闘、アイテムの取得・装備・ドロップ、商人との売買や宿泊、住民との会話、ワールドマップ上のファストトラベル、キャラクター作成（クラス生成の質問を除く）が実装されている。ポーション・使用アイテム、クエスト、魔法、セーブ・ロードは未実装。READMEは、1994年のDOSゲーム『The Elder Scrolls: Arena』を再現するため、クリーンルーム方式で一から開発するオープンソースエンジンと説明している。

## 目的・背景

- 『The Elder Scrolls: Arena』を現代的なエンジンで再現し、品質改善を加えることを目指すプロジェクト。ゲームアセットは配布していない。

## 依存関係

- Windows版のREADME記載の一般的な問題対処として、起動時にMSVCP141.dllがない場合はVisual C++ Redistributable（X64）、音が出ずalcOpenDevice()警告がある場合はOpenAL 1.1の導入が案内されている。LinuxではVulkan描画で起動時にクラッシュする場合、Vulkanドライバーとしてmesa-vulkan-driversの導入が案内されている。

## 実行条件

- READMEにはWindows、Debian系Linux、macOS向けのビルド入手・起動手順がある。ゲーム本編のアセットは別途必要。Windowsはアセットを含むArenaの入手後、OpenTESArenaのZIPを展開してotesa.exeを実行する。Linuxの手動導入ではwget、unzip、rarを使い、Arena106Setup.zip内のArena106.exeからデータを展開してrun.shを実行する。macOSの手動導入ではArenaのデータを展開し、アプリ内のContents/Resources/dataへ配置する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのWindows手順: Steam、GOGまたはBethesdaの案内先から『The Elder Scrolls: Arena』を入手し、公式ReleasesからWindowsビルドを取得してZIPを展開し、otesa.exeを実行する。Linux・macOSを含む詳細手順は公式READMEを参照。

## 変更履歴

- 2026-12-09: 初回登録
