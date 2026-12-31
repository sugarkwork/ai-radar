---
name: "hopdesk"
genre: "other"
url: "https://github.com/bahdotsh/hopdesk"
flags: ["unverified"]
risk_notes: "READMEによると、LinuxとAndroidはmacOS・Windowsより実機でのテストが少ないとのことです。"
repo: "bahdotsh/hopdesk"
stars: 2
forks: 0
open_issues: 0
size_kb: 766
language: "Rust"
created: "2026-12-23"
updated: "2026-12-30"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/twryunosuke/status/2138480841609376079"]
fetched_at: "2026-12-31T09:38:59.129727+00:00"
---

# hopdesk

## 出来ること

- 同じローカルネットワーク上の複数デバイス間で、画面端を越えてキーボードとマウスを切り替え、テキスト・画像・ファイルなどを共有するソフトウェアKVM。READMEではmacOS、Windows、Linuxに加え、トラックパッド兼キーボードとして使うAndroidに対応するとしています。

## 目的・背景

- 複数のコンピューターをケーブルや専用切替器なしで操作することを目的とするソフトウェアです。READMEでは、デバイス間の通信は利用者自身のネットワーク上で暗号化され、サーバーやアカウント、ルーター設定は不要と説明されています。

## 依存関係

- README記載の実行条件として、Linuxではglibc 2.34以降とlibxkbcommonが必要です。WindowsでVCRUNTIME140.dllが見つからない場合はMicrosoft Visual C++ Redistributableの導入が案内されています。

## 実行条件

- macOS 11以降（Apple siliconまたはIntel）、Windows 10以降（64-bit x64）、Linux（WaylandはGNOME 45以降またはKDE Plasma 6.1以降、X11も対応）、Android 8以降（64-bit ARM）。デバイスは同じローカルネットワークに接続します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 各デバイスに公式リリースから対応ファイルを入手して起動します。デバイス一覧から相手を選び、表示された6桁の番号を入力して一度リンクします。設定ページで画面の並びを配置すると、ポインターを画面端から移動して操作対象を切り替えられます。READMEにはmacOS、Windows、Linux、Android別の導入手順もあります。

## 変更履歴

- 2026-12-31: 初回登録
