---
name: "NootedYellow"
genre: "other"
url: "https://github.com/umeow0716/NootedYellow"
repo: "umeow0716/NootedYellow"
license: "unknown"
stars: 18
language: "C++"
created: "2026-09-25"
updated: "2026-12-16"
forks: 2
open_issues: 0
commits_30d: 70
commit_cadence: "daily"
commits_90d: 100
size_kb: 49618
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは取得済み情報でunknown。READMEに利用条件の記載を確認できないため、ライセンスと利用条件は不明。機能・対応状況はREADMEの記述で、独立した実機検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/shenxiankk/status/2131122279211995340"]
fetched_at: "2026-12-27T23:34:49.260945+00:00"
---

# NootedYellow

## 出来ること

- READMEでは、TahoeのIce LakeグラフィックスドライバをGen12向けに変換するICL構成でMetal 3、WindowServerの透明・ぼかし効果、ハードウェアOpenGL/OpenCL、GPU上のMPS・MPSGraph・Core ML、SafariのWebGL/WebGL2/WebGPU、H.264・HEVCのデコードとエンコード、VP9デコード、画面録画を対応機能として記載。Looking Glass経由で1920×1080・最大144 Hz、QEMU virtio-vgaで60/120/144 Hzの表示モードを記載している。WebGPUは一度の設定が必要。

## 目的・背景

- Intel Xe-LPのSR-IOV仮想機能をQEMU/KVMのmacOS Tahoeゲストに渡し、Tahoe付属のIce Lakeドライバが出すGen11命令・コマンドをGen12向けにコンパイル時および送信時に変換するLiluプラグイン。READMEによれば、対象構成はRaptor Lake-P内蔵GPU（i7-13620H、8086:a7a8）で、ホスト側にi915-sriov-dkmsを使う。

## 依存関係

- README記載の基本構成はmacOS Tahoe、Lilu 1.7.2以上、SR-IOVのVFを有効にしたLinuxホスト上のi915-sriov-dkms。ICL構成のMetal/OpenGLにはTahoe付属のドライバを使う。ハードウェア動画機能にはメディアアダプタが必要で、ゲスト側でビルドする場合はCommand Line Toolsが必要。

## 実行条件

- READMEではTahoe 26.7（25G229）、26.7.2（25G332）、26.7.3（25G342）で動作すると記載。試用済みGPUはi7-13620H内蔵GPUの8086:a7a8のみで、ほかの第12〜14世代Xe-LP GPUは未試用。Tahoe以外、複数ディスプレイ、1920×1080を超える解像度、スリープ・復帰は非対応と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのICL構成手順：1) ゲストのOpenCoreにLilu.kextとNootedYellow.kextを追加し、起動引数`-nyicl nysched=4 -nymediaadapter`を設定（Liluを先に指定）。2) `NootedYellowICLMTLDriver.bundle`と`NootedYellowICLGLDriver.bundle`を`sudo tools/install-bundle.sh`で導入。3) ハードウェア動画機能が必要なら、ゲストで`sudo tools/nyva/install.sh`を実行してメディアアダプタをビルド・導入。4) 再起動し、System Informationと`sudo dmesg | grep nyellow`で確認。SafariのWebGPUを使う場合は`defaults write -g WebKitAllowWebGPUOnVMs -bool YES`を一度実行する。

## 変更履歴

- 2026-12-27: 初回登録
