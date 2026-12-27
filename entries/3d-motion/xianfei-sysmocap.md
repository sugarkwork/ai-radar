---
name: "SysMocap"
genre: "3d-motion"
url: "https://github.com/xianfei/SysMocap"
repo: "xianfei/SysMocap"
license: "MPL-2.0"
stars: 3305
language: "JavaScript"
created: "2022-03-09"
updated: "2026-12-01"
forks: 491
open_issues: 41
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 329611
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131796226458698036"]
fetched_at: "2026-12-27T08:00:43.556720+00:00"
---

# SysMocap

## 出来ること

- 公式READMEによると、SysMocapは映像駆動のリアルタイムモーションキャプチャと3Dバーチャルキャラクター描画を行う、VTuber・Live・AR/VR向けのクロスプラットフォームアプリです。全身モーションキャプチャ、モデルビューア（ボーン表示・衣装操作）、OBS配信連携を紹介しています。VRM 0.x/1.0とMixamo形式FBXのスケルトン自動検出に対応し、異なる構造のスケルトンは手動で割り当てると説明されています。これらはREADMEに記された機能で、独立した実機検証ではありません。

## 目的・背景

- カメラ映像からキャラクターを動かし、VTuber配信やアバター表示に使うことを想定したプロジェクトです。READMEでは、モーションキャプチャにMediaPipe Holistic、モーションデータ計算にKalidokitを利用すると記載されています。

## 依存関係

- ソースから実行する場合はNode.jsが必要とREADMEにあります。依存パッケージの一覧はリポジトリのpackage.jsonを参照するよう案内されています。

## 実行条件

- READMEでは、Windows 10/11向けにx64・ARM64のポータブル版とインストーラー、macOS 10.15以降のIntel向けとApple Silicon向けDMGを案内しています。Linuxはソースコードのみ利用可能とされています。macOSではアプリをApplicationsフォルダへ移動して起動します。

対応言語: READMEは多言語ソフトウェアとして英語・中国語を挙げています。（出典: https://github.com/xianfei/SysMocap）
日本語対応: READMEが明記するソフトウェア言語は英語・中国語です。日本語UI対応の明記は確認できません。日本語フォントの記載はUI言語対応の根拠にはなりません。（出典: https://github.com/xianfei/SysMocap）

## 最短手順

- ソースから起動する手順（README記載）：
```shell
git clone https://github.com/xianfei/SysMocap.git
cd SysMocap
npm i
npm start
```
ビルド済み版は公式Releasesから取得します。Windowsポータブル版はアーカイブを展開してSysMocap.exeを実行し、macOS版はDMG内のSysMocap.appをApplicationsへ移動して起動する手順です。

## 変更履歴

- 2026-12-27: 初回登録
