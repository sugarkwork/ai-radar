---
name: "SnapRef"
genre: "image-gen"
url: "https://github.com/ArcAnima/SnapRef"
repo: "ArcAnima/SnapRef"
license: "Apache-2.0"
language: "Python"
created: "2026-10-29"
updated: "2026-12-25"
stars: 377
forks: 15
open_issues: 4
commits_30d: 23
commit_cadence: "daily"
commits_90d: 72
size_kb: 43300
archived: false
flags: ["unverified"]
risk_notes: "元投稿のSnapRef v3に関する再学習枚数、性能、ファイル容量、ワークフロー数、速度低下は、READMEが説明するMoss v4とは別版の主張であり、このREADMEでは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2131719957121749034"]
fetched_at: "2026-12-27T10:20:52.164684+00:00"
---

# SnapRef

## 出来ること

- 公式READMEによると、SnapRef Moss v4はComfyUI上で人物参照と画風参照を使う画像生成用ノード／アダプター。Character、Character & Style、Style、Mixの各モードがあり、人物1人の複数ビューや、2〜4人の別キャラクター参照を扱う設定が説明されている。READMEには参照順だけでは人物の位置は固定されず、混雑した画面では衣服や小物が人物間で入れ替わることがあると記載されている。

## 目的・背景

- READMEは人物参照と画風参照を組み合わせてシーンを生成する用途を案内している。SnapRef Moss v4はMOSS-Image Base向けで、Anima向けにはSnapRef v3と別ノードを使うよう案内されている。

## 依存関係

- READMEのクイックスタートでは、ComfyUIのネイティブMOSS-Image対応ビルド、SnapRef Mossノード、MOSS-Image Base、Qwen 3.5 9Bテキストエンコーダー、FLUX.2 VAEが必要なファイルとして示されている。

## 実行条件

- READMEではComfyUI 0.49.0とH100でワークフローをテストしたと作者が記載。FP32アダプターは2.91 GB、FP8は740 MBと記載され、FP8はノード読み込み時にBF16へ戻すと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ネイティブMOSS-Image対応のComfyUIを用意する。2. `comfyui_nodes/snapref_moss`を`ComfyUI/custom_nodes/`へコピーするか、README記載のv4ノードZIPを展開する。3. FP32またはFP8のアダプターと、MOSS-Image Base・Qwen 3.5 9B・FLUX.2 VAEを指定フォルダーへ配置する。4. ComfyUIを再起動し、スターターワークフローを読み込んでノード内でアダプターを選ぶ。詳細な手順と配置先は公式README参照。

## 変更履歴

- 2026-12-27: 初回登録
