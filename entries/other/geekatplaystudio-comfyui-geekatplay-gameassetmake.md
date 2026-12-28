---
name: "Geekatplay GameAssetMake"
genre: "other"
url: "https://github.com/GeekatplayStudio/ComfyUI-Geekatplay-GameAssetMake"
repo: "GeekatplayStudio/ComfyUI-Geekatplay-GameAssetMake"
license: "MIT"
stars: 45
language: "Python"
created: "2026-07-28"
updated: "2026-12-10"
forks: 9
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1602
archived: false
flags: ["unverified"]
risk_notes: "機能・効果は公式READMEにある作者の説明で、独立した動作確認は未実施（unverified）。実用性と再現性は未確認。READMEの提示部分では依存関係や実行条件の詳細を確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2137247144759189889"]
fetched_at: "2026-12-28T05:33:59.100411+00:00"
---

# Geekatplay GameAssetMake

## 出来ること

- 公式READMEによると、ゲームのコンセプトからアセット一覧と各アセットのコンセプト画像を作り、ギャラリーで個別に確認・承認した後、Tripo3D、Meshy、Hitem3DまたはローカルのHunyuan3D 2.1を使って3D生成する構成。READMEはPBRテクスチャ、オートリグ、FBX/GLB出力、Unreal Engine 5・Unityへの取り込み、Scene Directorによる構造化テンプレートの配置計画も説明している。これらはREADME上の作者の説明であり、動作・出力品質は未確認。

## 目的・背景

- READMEは、本プロジェクトをゲームそのものやゲームロジックを作るものではなく、ゲームに使うアセットを生成してエンジンへ渡すComfyUIカスタムノードパックと位置づけている。

## 依存関係

- 提示されたREADME部分から依存関係の全体像は確認できない。READMEにはComfyUI用カスタムノードパックであること、ローカル生成経路ではHunyuan3D 2.1を使うこと、Scene Element ExtractorのGrabCut処理にはOpenCVがインストールされている場合に利用すると記載されている。

## 実行条件

- READMEによるとComfyUI上で使用し、クラウド経路はTripo3D、MeshyまたはHitem3D、ローカル経路はGPU上でHunyuan3D 2.1を実行する構成。Unreal Engine 5・Unityへの連携も説明されている。必要な各サービスのアカウント・認証条件、GPU要件、対応バージョンの詳細は提示されたREADME部分では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明に沿った流れは、ComfyUIでゲームコンセプトを入力し、生成されたアセット一覧とコンセプト画像をギャラリーで確認して個別に承認し、3D生成設定を選んで生成、最後にUnreal Engine 5またはUnityへ渡すこと。Scene Directorを使う場合は、構造化テンプレートの配置案をLayout Mapで確認してから生成する。手順の再現性は未確認。

## 変更履歴

- 2026-12-28: 初回登録
