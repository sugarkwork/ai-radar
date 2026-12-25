---
name: "An Experiment in Unity Scene Creation with GPT-6.3 Astra"
genre: "3d-motion"
url: "https://github.com/keijiro/astra-cp-street"
flags: ["unverified"]
risk_notes: "作者の記録では所要時間は30分6.757秒、費用はAPI料金換算の推定11.10ドル。実請求額は不明。自由移動用の衝突判定はなく、内部空間は見える範囲のみ。スタンドアロンビルドは未検証。ライセンスは取得情報では不明。 GitHub APIでライセンスを確認できていません。"
repo: "keijiro/astra-cp-street"
stars: 27
forks: 3
open_issues: 0
size_kb: 30919
language: "C#"
created: "2026-12-16"
updated: "2026-12-17"
archived: false
license: "unknown"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/nagi_aiwatch/status/2133511196716450232"]
fetched_at: "2026-12-25T05:04:21.875547+00:00"
---

# An Experiment in Unity Scene Creation with GPT-6.3 Astra

## 出来ること

- Unityのインポート時にC#でサイバーパンク街路を生成する。作者によると61メッシュ、427,048三角形、87点光源で構成され、4つの構図を切り替えて閲覧できる。外部モデリングツールなしで形状を再生成できる。

## 目的・背景

- 作者はコンセプトアートの雰囲気、視覚密度、手描き風の表現を優先した。単一の依頼文でCodexを動かした実験で、街路の配置やケーブルの形状には乱数シードを使用している。

## 依存関係

- Unity 6000.7.0f1とURP 17.7。生成済みのPNGは同梱。PNGを再生成する場合のみ、macOS、Python 3、Pillow、NumPy、SciPy、Hiragino Kaku Gothic W3、ArialがREADMEの指定条件。

## 実行条件

- 作者はMetal上のUnity Editorでシーンを確認した。Play Modeへの移行時に街路の生成は不要。自由移動用の衝突判定はなく、単体ビルドは未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Unity 6000.7.0f1でAssets/AfterRain.unityを開き、Play Modeに入る。Gameビューを選択し、数字キー1〜4で視点を切り替える。表示比率は3:2を推奨。生成コードを編集した場合は再コンパイル後、Nocturne.quarterをReimportする。

## 変更履歴

- 2026-12-25: 初回登録
