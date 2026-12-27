---
name: "On-device 3D scanner"
genre: "other"
url: "https://github.com/NorbertKlockiewicz/on-device-3d-scanner"
repo: "NorbertKlockiewicz/on-device-3d-scanner"
license: "MIT"
stars: 37
language: "TypeScript"
created: "2026-09-03"
updated: "2026-09-04"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 585
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値（iPhone 16 Pro）とCoreMLの障害・回避策は作者の報告で、独立検証されていない。Androidはコード経路があるとの記載のみで、作者も実機ベンチマーク未実施としている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2132015162617954555"]
fetched_at: "2026-12-27T02:57:38.705215+00:00"
---

# On-device 3D scanner

## 出来ること

- 8枚の写真（カメラ撮影またはライブラリ選択）から深度・信頼度・カメラ姿勢を推定し、共有空間に点群を配置して指で回転・拡大縮小できる3D表示を作る。READMEによると、推論は端末内で実行され、モデルを取得・キャッシュした後は機内モードでも利用できる。

## 目的・背景

- LiDARやARKitセッションを使わず、複数視点の写真からスキャンを作る構成。作者は、SfM・特徴点マッチング・シーンごとの最適化を使わず、Depth Anything 3の推定結果から点群を構成すると説明している。

## 依存関係

- react-native-executorchでDepth Anything 3を実行し、TypeGPUとreact-native-wgpuで点群を描画する。画像処理にはSkiaを使用。モデルの自前エクスポートにはexecutorch==1.4.1、Depth Anything 3のリポジトリ、DA3-SMALLの重みが必要とREADMEに記載。

## 実行条件

- README記載の起動手順は `npm install` の後に `npx expo run:ios` または `npx expo run:android`。iOSはXcode、AndroidはAndroid Studio / SDKが必要。実機iPhoneではXcodeで選択した無料のApple開発者署名IDが必要とされる。Expo Goは必要なネイティブモジュールを読み込めないため非対応。モデルは初回にHugging Faceから取得され、BASEモデルのiOS向けサイズは約480MBと作者が記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 被写体の周囲を小刻みに移動して、隣り合う写真の重なりを多くしながら8枚を撮る（またはライブラリから8枚選ぶ）。
2. Skiaで各写真を420×560にリサイズし、ImageNet統計で正規化する。
3. 8枚をまとめてDepth Anything 3へ入力し、各視点の深度・信頼度・姿勢を得る。
4. 姿勢からカメラを復元し、各画素を共通の3D空間へ逆投影する。信頼度しきい値、深度境界の除去、ボクセル重複除去を適用する。
5. 残った点をGaussian splatとして描画する。

READMEは、深度境界の画素を隣接画素との差が8%を超える場合に除去する設定例、およびBASEのCoreMLでCPU+GPUを指定する回避策も説明している。

## 変更履歴

- 2026-12-27: 初回登録
