---
name: "Stunt Rally 3"
genre: "other"
url: "https://github.com/stuntrally/stuntrally3"
repo: "stuntrally/stuntrally3"
license: "GPL-3.0"
stars: 240
language: "C++"
created: "2022-10-24"
updated: "2026-12-24"
forks: 38
open_issues: 12
commits_30d: 55
commit_cadence: "daily"
commits_90d: 100
size_kb: 1522536
archived: false
flags: ["unverified"]
risk_notes: "READMEはゲームのデータ（アート・データ）のライセンスをdata/内の各種 _*.txt と docs/data.md に委ねており、このREADMEだけでは個々の素材の利用条件は確認できない。READMEには編集時にundoがないと記載。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123227256336388599"]
fetched_at: "2026-12-24T11:41:01.172971+00:00"
---

# Stunt Rally 3

## 出来ること

- 3Dラリーゲーム。内蔵トラックエディターでトラックを作成・変更し、保存後にゲーム内でテストできる。READMEは3.3の内容として232トラック、40のsceneries、33車両を記載。マルチプレイと画面分割は最大6人で、公式サーバーはない。

## 目的・背景

- GNU/LinuxとWindows向け。砂利などの滑りやすい路面でのラリー走行に、ジャンプ、ループ、パイプなどのスタント要素やSF風の車両・ロケーションを組み合わせたゲーム。READMEによると、SR 3.xはOgre-Next 3.0をレンダリングに、VDriftをシミュレーションに使用する。

## 依存関係

- ゲーム利用時の依存関係はREADMEに列挙なし。ソースからビルドする場合、Linux向け手順はDebian系、Windows向けは依存関係をソースから先にビルドする手順とされている。

## 実行条件

- GNU/LinuxまたはWindows。READMEは中〜高性能の専用GPUを必要とするとし、起動・描画設定についてOpenGL 3以降を推奨、Windowsの内蔵GPUやノートPCではVulkanがよい場合があると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ゲーム起動後、Welcome画面またはCtrl-F1でクイックセットアップを確認し、OptionsでGPUに合う描画プリセットを選んで再起動する。トラック編集ではF1またはチルダでGUI表示を切り替え、Tabでカメラ／編集モードを切り替える。Ctrl-F1で編集項目を確認し、F4で保存、保存後にゲームでテストする。undoはないため、READMEは頻繁な保存と必要に応じた手動バックアップを案内している。

## 変更履歴

- 2026-12-24: 初回登録
