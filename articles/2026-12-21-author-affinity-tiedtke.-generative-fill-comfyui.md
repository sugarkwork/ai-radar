---
name: "Affinity向け tiedtke. Generative Fill と ComfyUI の連携手順"
genre: "article"
url: "https://vfx-desk.com/articles/ccxjvc"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "プラグイン自体の利用条件は記事と配布ページの説明から確認できない。記事は生成結果と所要時間を実測していないと明記しており、機能・効果の記述は配布者の説明に基づく。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/VFXDESK/status/2138105002275357180"]
fetched_at: "2026-12-30T23:17:00.032393+00:00"
---

# Affinity向け tiedtke. Generative Fill と ComfyUI の連携手順

## テーマ

- Affinityの選択範囲と文章の指示を使い、ComfyUI経由で画像を描き足すプラグイン「tiedtke. Generative Fill」の導入・利用手順。記事によると、生成結果は新しいピクセルレイヤーとして元の書類に追加される。

## 著者の主張

- 記事および配布者の説明では、写り込んだ物の除去や追加、服・家具・素材の置き換えに利用でき、自作のComfyUIワークフローもAPI形式で追加できる。利用にはWindows、スクリプト機能のあるAffinity、ローカルComfyUI、Python 3.10以降とPillow、対応モデル等が必要とされる。配布者はWindows 10/11、.NET Framework 4.8、Affinity 3.3での確認を記載している。

## 裏取り・注意点

- 記事にはZIP展開とSetup.exeの実行、AffinityのSettings → Scriptingでスクリプトを有効化してフォルダーアクセスを許可する手順、起動用スクリプトをScript Editorに登録する手順、選択範囲・モデル・指示文を指定して実行する手順がある。配布ページでも導入・使用手順と要件を確認した。これらは記事と配布者が示す内容で、独立した実機検証や生成結果の測定は確認していない。配布者はモデルや必要ノードを別途用意する必要があると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日・手順・条件）: https://vfx-desk.com/articles/ccxjvc
配布者の商品ページ（機能・導入手順・要件）: https://tiedtke.gumroad.com/l/generativefill

## 変更履歴

- 2026-12-30: 初回登録
