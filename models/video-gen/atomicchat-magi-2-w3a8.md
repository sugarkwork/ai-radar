---
name: "AtomicChat MAGI-2 W3A8"
genre: "video-gen"
url: "https://huggingface.co/AtomicChat/MAGI-2-W3A8"
model: "AtomicChat/MAGI-2-W3A8"
license: "other"
downloads: 0
likes: 33
created: "2026-12-29"
updated: "2026-12-29"
flags: ["unverified"]
risk_notes: "モデルページの見出しはMAGI-2 482Bとする一方、同じページのモデルサイズ欄は212B params、Q3のチェックポイント容量は214.73 GBと記載しています。482Bというパラメータ数はこの配布ページ内で確認できず、記載が食い違っています。配布者の実行報告は独立実測ではありません。ライセンスは非商用利用向けで、営利団体の内部評価を含む商用利用にはSand AIの事前の書面許可が必要と記載されています。"
type: "model"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/sep_is_heim/status/2138029793526612218"]
fetched_at: "2026-12-30T05:46:55Z"
---

# AtomicChat MAGI-2 W3A8

## 出来ること

- 配布ページでは、MAGI-2のW3A8量子化チェックポイントをComfyUIで使い、音声付き動画を生成するモデルとして案内されています。配布者はRTX 5070 12 GBでの実行例として、1本の生成に11分23秒、ピークGPU使用量7.80 GiBと記載しています。

## 目的・背景

- Atomic ChatがSand AIのMAGI-2を量子化した独立チェックポイントとして公開しています。ページの見出しには482Bとありますが、同ページのモデルサイズ欄は212B paramsと記載しています。数値の不一致は解消できません。

## 収録ファイル

- 配布ページの手順では、W3A8のSafetensors 41 shard、index、config、量子化設定、チェックサム、LICENSE、NOTICE、音声正規化統計ファイルを案内しています。実行には別配布のテキストエンコーダーとtokenizer、TurboVAED、EAR VAEも必要とされています。

## 実行条件

- 配布ページで記載されたテスト環境はLinux x86-64、Python 3.12、PyTorch 2.11.0+cu128、ComfyUI 0.50.0です。配布者のRTX 5070例では、生成グラフ実行中のシステムメモリは27.12 GB、ファイルキャッシュを含むセットアップ中は46.63 GBに達したとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの案内に従い、対応するComfyUIワークフローを選びます。Atomic経路ではAtomicノードを導入し、12 GB向けのsingle-clip graphを使います。Hugging Face CLIで配布ページ記載のリビジョンを指定してモデルと依存ファイルを配置し、ComfyUIを再起動してからグラフを実行します。

## 変更履歴

- 2026-12-30: 初回登録
