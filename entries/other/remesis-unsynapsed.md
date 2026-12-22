---
name: "UnSynapsed"
genre: "other"
url: "https://github.com/remesis/UnSynapsed"
flags: ["unverified"]
risk_notes: "READMEによると、実機での検証、macOS・Linuxのネイティブ環境でのテスト、旧形式のインポート、重複処理、一部のWindowsドライバー依存のキー変更には未完了の点があります。対応状況はデバイスカタログで確認してください。"
repo: "remesis/UnSynapsed"
stars: 82
forks: 9
open_issues: 6
size_kb: 85673
language: "Rust"
created: "2026-12-18"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 33
commits_90d: 33
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135001304733044911"]
fetched_at: "2026-12-22T07:32:17.230086+00:00"
---

# UnSynapsed

## 出来ること

- 公式READMEでは、ボタンの再割り当てやショートカット、HyperShiftの第2レイヤー、キー入力・クリックの記録とマクロ編集、DPI段階・スクロール・ポーリングレートの調整、ライティングやスリープ・低バッテリー閾値の設定を説明しています。対応状況はOS・デバイスにより異なるため、公式デバイスカタログで確認してください。

## 目的・背景

- Windows・macOS・Linux向けのRazer Synapse代替を目指すRust製デスクトップアプリです。READMEは、プロファイルとマクロをローカルに保存し、オフラインで動作し、アカウント不要でテレメトリーを収集しないと説明しています。

## 依存関係

- ビルドする場合はRustと各プラットフォーム向けツールが必要とREADMEにあります。各ツールの詳細は公式ビルドガイドを参照してください。

## 実行条件

- README記載の対象OSはWindows、macOS、Linuxです。配布アーカイブはWindowsがZIP、LinuxとmacOSがtar.gzで、OSとプロセッサに合うものを選びます。署名確認後に展開し、WindowsではUnSynapsed.exe、Linux・macOSでは./UnSynapsedを起動します。実機検証やmacOS・Linuxのネイティブ環境でのテストには未完了の点があるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式リリースからOSとプロセッサに合うUnSynapsed配布アーカイブを取得します（Source codeは選びません）。2. 公式ガイドの手順でダウンロードを検証し、展開します。3. WindowsではUnSynapsed.exe、Linux・macOSでは./UnSynapsedを起動します。Synapseから移行する場合、初回起動時にデバイスプロファイル、マクロ、または両方を選択し、Review importで追加・スキップ対象を確認してからインポートします。

## 変更履歴

- 2026-12-22: 初回登録
