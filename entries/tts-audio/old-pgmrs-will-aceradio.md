---
name: "ACE Radio"
genre: "tts-audio"
url: "https://github.com/old-pgmrs-will/AceRadio"
repo: "old-pgmrs-will/AceRadio"
license: "MIT"
stars: 5
language: "Python"
created: "2026-12-15"
updated: "2026-12-15"
forks: 1
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 308
archived: false
flags: ["unverified"]
risk_notes: "READMEでは検証済み環境はmacOSのみとされている。Windows・Linuxでの起動、再生、生成は未確認。生成音声とACE MusicモデルはリポジトリのMITライセンスとは別扱いで、ACE Music v1 Flash Community Licenseが適用される。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/old_pgmrs_will/status/2133175170475151366"]
fetched_at: "2026-12-25T21:47:44.940978+00:00"
---

# ACE Radio

## 出来ること

- ACE Music CLIで楽曲を生成しながら連続再生する、ターミナル上のラジオ風プレーヤー。プレイリスト操作、WinAmp風スペクトラム表示、10種類のスペクトラム配色テーマを備える。

## 目的・背景

- READMEでは、ACE Musicによる生成トラックの連続再生と、スペクトラム表示・プレイリスト操作を一画面にまとめるアプリとして説明されている。

## 依存関係

- uv、ACE Music CLI（`acemusic`）、ffmpegが必要。Python 3.11以上。依存Pythonパッケージは起動時にuvで解決される。ACE Musicの初回セットアップには数GBのディスク容量とモデルのダウンロード時間が必要になる場合がある。

## 実行条件

- READMEで検証済みとされるのはmacOS。Windows・Linuxでの動作は未確認。生成処理にはACE Music CLIとモデルが必要で、再生およびスペクトラム表示にはffmpegを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 出力先を指定して `chmod +x ace-radio` の後に `./ace-radio ~/Music/ace-radio` を実行する。出力先フォルダは必須で、存在しなければ作成される。生成条件は `-p`（プロンプト）、`-d`（秒数）、`-f`（mp3/wav/flac）で指定でき、`g` で無限生成を開始・停止する。

## 変更履歴

- 2026-12-25: 初回登録
