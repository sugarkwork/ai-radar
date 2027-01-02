---
name: "Hermes Blood Plugins"
genre: "agent-framework"
url: "https://github.com/SamueleBassoli/hermes-blood-plugins"
repo: "SamueleBassoli/hermes-blood-plugins"
license: "MIT"
stars: 82
language: "Python"
created: "2026-12-27"
updated: "2026-12-28"
forks: 6
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 23
archived: false
flags: ["unverified"]
risk_notes: "macOSはApple Siliconのみ想定で未テストです。Windows単体ではページ取得に対応しますが、ブラウザー操作には対応せず、READMEではWSL2が必要です。README記載の手順・テスト結果を独立環境で再確認したものではありません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2139210181976244393"]
fetched_at: "2027-01-02T06:16:17.807007+00:00"
---

# Hermes Blood Plugins

## 出来ること

- Hermes Agentの`web_extract`でページをMarkdownとして読み取るバックエンド、およびHermesのブラウザーツールでクリック、入力、ログイン、スクリーンショットを行うエンジンとしてBlood Browserを利用できます。READMEではローカル実行、アカウント・APIキー・月間利用枠が不要と説明されています。

## 目的・背景

- Blood BrowserをHermes Agentのページ取得・ブラウザー操作に接続する2つのプラグインと設定手順を提供します。ページ取得だけならWindows単体にも対応し、ブラウザー操作はLinuxまたはWSL2上で利用する構成です。

## 依存関係

- Hermes Agent、リポジトリ内の対応プラグインとインストールスクリプト、Blood Browserバイナリが必要です。バイナリは各インストールスクリプトでチェックサム検証するとREADMEに記載されています。Windowsでブラウザー操作を使う場合はWSL2とLinux版バイナリが必要です。

## 実行条件

- READMEの対応表では、Linux x64/arm64はページ取得とブラウザー操作に対応（x64でテスト済み）、Windows単体はページ取得のみ、Windows + WSL2は両方に対応します。macOSはApple Siliconで動作する想定ですが未テストです。Blood 0.1.10（2026年12月）の既知の制限として、動的ページの読み込み完了通知が早い場合があること、WSLのスクリーンショットで絵文字やCJK文字が欠ける場合があること、Markdown出力にメニューやCookieバナーが残ること、強いボット対策のあるサイトではブロックされる場合があることが挙げられています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の`hermes plugins install`で`web/blood`を導入し、ブラウザー操作を使う対応環境では`browser/blood`も導入します。2. OSに対応する`install-blood.sh`または`install-blood-windows.ps1`を実行してBlood Browserをインストールします。3. `hermes plugins enable`でプラグインを有効化し、`hermes config set web.extract_backend blood`と、対応環境では`hermes config set browser.cloud_provider blood`を設定します。4. Hermesが使うPythonで各プラグインの`test_provider.py`を実行します。READMEは各テストが`ok`を出すことを確認手順として示しています。

## 変更履歴

- 2027-01-02: 初回登録
