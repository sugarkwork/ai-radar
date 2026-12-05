---
name: "Airhand"
genre: "agent-framework"
url: "https://github.com/sqlpxc/airhand"
repo: "sqlpxc/airhand"
license: "MIT"
stars: 1504
language: "Rust"
created: "2026-10-31"
updated: "2026-11-23"
forks: 141
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5013
archived: false
flags: ["unverified"]
risk_notes: "LinuxホストはX11デスクトップのみ対応で、現時点ではソフトウェアエンコード。Androidはアクセシビリティサービスを有効にするまでは視聴のみ。iOS/iPadOSは画面共有が視聴のみ。README記載の性能値は作者の報告で、独立実測としては確認していない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/awe0_io/status/2119691742622675047"]
fetched_at: "2026-11-23T18:15:51.582133+00:00"
---

# Airhand

> 出典の確認日時: 2026-11-23 18:15 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- QUICを使って画面を遠隔操作するデスクトップアプリ。Windows、macOS、Linux、Android、iOS/iPadOSをホストまたは操作側として利用でき、ブラウザーのWebコンソールは操作側に対応する。画面・音声の転送、クリップボード同期、複数画面の操作などを備える。ホストと操作側は自己ホスト型リレーを介して接続し、可能な場合は直接経路も試す。READMEはGPUエンコード、低遅延化や最大120 fpsを説明している。README中の4K画面を1080pで配信する際のAV1約7 ms/フレームという値は作者の報告。

## 目的・背景

- 画面転送の遅延やネットワークの揺らぎを抑えながら、離れた端末の画面や入力を共有・操作する用途。リレーは自分で設置する方式で、READMEではDocker Composeによる導入を案内している。

## 依存関係

- リレーサーバーの設置にDocker Composeを使用する手順がREADMEに記載されている。プラットフォームごとの追加条件はREADME記載の制限を参照。

## 実行条件

- README記載の対応環境はWindows 10/11、macOS 13以降、Linux（X11のみ）、Android 7以降、iOS/iPadOS 17以降。ブラウザー操作側はChrome/Edge、Safari 16.4以降、Firefox 130以降。macOSホストは画面・システム音声収録とアクセシビリティの権限が必要。Linuxホストはソフトウェアエンコード。Androidはアクセシビリティサービスを有効にするまで視聴のみで、iOS/iPadOSは操作側として利用できるが、端末自身の共有は視聴のみ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: UIの対応言語として日本語の記載はない。英語と簡体字中国語に対応するとREADMEにあるため、日本語UI対応は確認できない。（出典: https://github.com/sqlpxc/airhand）

## 最短手順

- READMEのQuick startに従い、両端から到達できるマシンにDocker Composeでリレーを設置し、ホストと操作側を同じv10リビジョンからビルドする。ホストが表示する6桁の制御コードを操作側に入力して接続する。READMEは作業中の0.3.1とし、異なるリビジョン由来のリレー・クライアント・Webサービスを混在させないよう記載している。

## 変更履歴

- 2026-12-05: 初回登録
