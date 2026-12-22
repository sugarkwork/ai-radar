---
name: "Blender-Kimodo-NeDO"
genre: "3d-motion"
url: "https://github.com/Moeary/Blender-Kimodo-NeDO"
repo: "Moeary/Blender-Kimodo-NeDO"
stars: 14
forks: 2
open_issues: 0
size_kb: 3756
language: "Python"
created: "2026-12-12"
updated: "2026-12-12"
archived: false
license: "GPL-3.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/dextune/status/2134529236614484425"]
fetched_at: "2026-12-21T07:59:55.429375+00:00"
---

# Blender-Kimodo-NeDO

## 出来ること

- READMEによると、KimodoでテキストからのSOMA動作生成、首フレームからの続き生成、両端間の補間を行い、NeDOで動的な衝突体を使った布料計算をローカルMDDにベイクできる。布料はメッシュまたはMarvelous Designer、PAC、OBJから用意できる。NPZで求解入力を出力し、NeDOのWeb画面でパラメータを調整できる。

## 目的・背景

- Blender内で動作生成と布料ベイクを接続するコミュニティ製拡張。KimodoとNeDOのモデル作者とは公式な所属関係がない。NPZにはメッシュと動作データが含まれるため、信頼できるサービスにのみ送信する。

## 依存関係

- 拡張はBlender同梱Pythonを使用。推論・シミュレーションには独立したKimodo-APIとNeDO-APIを使用し、片方だけの起動も可能。PMX、VMD、第三者製リターゲット機能には対応プラグインが別途必要になる場合がある。拡張の独自コードはGPL-3.0-or-later。サービスとモデルにはそれぞれ別のライセンスがある。

## 実行条件

- README指定はBlender 5.2以上とネットワークアクセス許可。サービスは同一マシンまたは別マシンに配置可能。NVIDIAではPixi、Ascendでは対応ARM64コンテナを優先する案内がある。布料用の衝突体には動作に追従し、トポロジーが固定された身体メッシュが必要。Python 3.11以上は開発用テストと拡張ビルドの条件。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 必要なAPIサービスを各リポジトリの手順で起動する。
2. Blenderの拡張設定でネットワークを許可し、「ディスクからインストール」でリリースのkimodo_nedo-1.0.0.zipを選ぶ。
3. 3DビューでNキーを押し、Kimodo + NeDO → API · サービス接続で各ルートURLを/v1なしで入力する。トークンを設定したサービスには対応するトークンを入力して接続確認する。遠隔接続にはHTTPSまたはSSHトンネルを使う。
4. Kimodo · 動作生成でテキストを選び、A person walks forward. を2秒で生成する。
5. 動作に追従する固定トポロジーの身体メッシュを衝突体に指定し、衣片を用意する。単位、固定点、縫い目、初期の貫通を確認する。
6. 沿用动作帧段で時間範囲を合わせ、NeDO · 布料烘焙で短区間を試算してから対象区間をベイクする。時間範囲の同期だけでは身体メッシュは動作に追従しないため、リグまたはリターゲットを設定する。

## 変更履歴

- 2026-12-22: 初回登録
