---
name: "WSM (Windows Subsystem for macOS)"
genre: "other"
url: "https://github.com/mxhm11cr/WSM"
repo: "mxhm11cr/WSM"
license: "Apache-2.0"
stars: 9169
language: "C++"
created: "2026-12-02"
updated: "2026-12-31"
forks: 623
open_issues: 117
commits_30d: 51
commit_cadence: "daily"
commits_90d: 62
size_kb: 39523
archived: false
flags: ["unverified"]
risk_notes: "READMEではアプリやハードウェアによって互換性が異なると説明されています。AMD・ARM64実機での対応範囲は拡大中とされています。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/shenxiankk/status/2130023790654394589"]
fetched_at: "2027-01-02T10:26:43.106179+00:00"
---

# WSM (Windows Subsystem for macOS)

## 出来ること

- Windowsデスクトップ上で対応するmacOSアプリを個別ウィンドウとして起動し、Windowsアプリと並べて使えます。タスクバーアイコン、スタートメニューやデスクトップのショートカット、共有クリップボード、Windows側のドライブやフォルダーへのアクセス設定に対応するとREADMEにあります。Safariの実行例も掲載されています。

## 目的・背景

- macOSのセットアップ、起動、バックグラウンドサービスをWSMが扱い、MacアプリをWindowsデスクトップのアプリ中心の操作に統合することを目的としています。

## 依存関係

- x64でハードウェア仮想化を使うには、ファームウェアで仮想化を有効にし、Windows Hypervisor Platformが利用可能で稼働している必要があります。Vulkan対応GPUが要件として記載されています。

## 実行条件

- Windows 10（21H2以降）またはWindows 11のIntel/AMD x64、またはWindows 11 ARM64が対象です。メモリは最低6 GBで、初回セットアップにはインターネット接続が必要です。ARM64ではWindowsのx64エミュレーションとQEMU TCGによるソフトウェアCPUエミュレーションを使うため、x64上のWHPXよりセットアップやCPU負荷の高い処理に時間がかかるとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式ReleasesからWSM-Setup-0.3.0.exeを取得してインストールし、WSMを開いてセットアップウィザードでmacOSランタイムを準備します。その後、対応アプリを追加するかライブラリ内蔵アプリを選び、WSMまたはショートカットから起動します。

## 変更履歴

- 2027-01-02: 初回登録
