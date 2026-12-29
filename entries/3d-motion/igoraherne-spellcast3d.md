---
name: "Spellcast3D"
genre: "3d-motion"
url: "https://github.com/IgorAherne/Spellcast3d"
repo: "IgorAherne/Spellcast3d"
license: "AGPL-3.0"
stars: 537
language: "Python"
created: "2026-11-25"
updated: "2026-12-17"
forks: 53
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 23097
archived: false
flags: ["unverified"]
risk_notes: "READMEは、構成要素ごとにライセンスが異なり、一部には非商用利用の制限があると記載。生成物の販売前に各構成要素の条件確認が必要。個々の外部モデルの利用条件や、記載された機能の実機での再現性はこのREADMEだけでは独立確認していない。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/TheArthiAI/status/2130298418476257748"]
fetched_at: "2026-12-29T02:08:31.332363+00:00"
---

# Spellcast3D

## 出来ること

- READMEによると、画像または複数視点の画像からテクスチャ付き高密度メッシュを生成し、リトポロジーでUV付き低ポリゴンメッシュを作成、詳細テクスチャを投影・ベイクする。GLB、FBX、OBJとPBRマップを出力できる。複数アセットを画像生成、3D生成、リトポロジー、投影の段階ごとにまとめて処理する設計。

## 目的・背景

- READMEでは、各段階でニューラルネットを一度読み込み、複数アセットに順次適用することで、モデルの読み込み直しを減らし、まとめて多くのゲーム向け3Dアセットを作ることを目的としている。時間短縮の効果はREADME上の説明であり、独立した実測結果は確認していない。

## 依存関係

- README記載の構成要素は、画像生成のQwen-Image 2.1（任意でFLUX.3 KleinまたはForge Neo）、3D生成のPixal3D（形状生成にHi3Dも任意）、任意の3D Refine、リトポロジーのTriFlow・LATO.2・Instant Meshes、Spellcast3D内蔵のベイカー。モデルやライブラリのダウンロードを含め、空き容量約103 GBが必要とされる。

## 実行条件

- README記載の要件は、Windows 10/11 64-bitまたはLinux 64-bit、NVIDIA GPU（VRAM 8 GB以上、GTX 10xx以降）、RAM 16 GB。Linuxはglibc 2.35以上、NVIDIAドライバー570以上、git・curl・unzip・Cコンパイラーが必要。Windows版はzipを展開してrun-browser/run-spellcast3d.batを起動。Linux版は展開先で./run-browser/run-spellcast3d.shを実行する。初回起動後、AIツールのインストールに30〜90分かかるとの記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHub ReleasesからOSに合うzipを取得し、短く英字のみのパスに展開する。Windowsはrun-browser/run-spellcast3d.bat、Linuxは展開先で./run-browser/run-spellcast3d.shを起動する。初回起動後、ブラウザーが開き、AIツールがバックグラウンドで導入される。

## 変更履歴

- 2026-12-29: 初回登録
