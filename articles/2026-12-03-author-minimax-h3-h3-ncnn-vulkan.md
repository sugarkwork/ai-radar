---
name: "零度博客：MiniMax H3 の h3-ncnn-vulkan ローカル導入手順"
genre: "article"
url: "https://www.freedidi.com/26223.html"
published: "2026-12-03"
flags: ["unverified"]
risk_notes: "記事は約3GBのVRAMで動作する可能性を述べるが、公式READMEの計画値は解像度・フレーム数により異なる。例として640×352・124フレームで2304 MiB、832×480・124フレームで3584 MiB。記事の「3GBで5秒程度」という条件を公式READMEで一律には確認できない。記事に記載された実用・再現性は独立検証していない。"
type: "article"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/lingdujiemi/status/2128839102015611288"]
fetched_at: "2026-12-05T07:34:56.099172+00:00"
---

# 零度博客：MiniMax H3 の h3-ncnn-vulkan ローカル導入手順

## テーマ

- 記事が紹介する h3-ncnn-vulkan を使った MiniMax H3 のローカル動画・音声生成と導入方法。登録対象は記事であり、記事内で紹介されるリポジトリや LocModel そのものではない。

## 著者の主張

- 著者は、量子化・蒸留なしで約3GBのVRAMから実行でき、Vulkan対応のNVIDIA・AMD・Intel GPUで動作すると主張している。また、LocModel v3.7.1での導入と手動導入を紹介。手動導入では、プロジェクトと起動スクリプトを配置し、記事記載の `pip install -U huggingface_hub` と `hf download nihui-szyl/h3-ncnn --local-dir models` の各 `--include` 指定でモデルを取得して起動する手順を示す。文生動画・音声用は約128GB、首尾フレーム用ファイル追加は約2.9GB、全モデルは約206GBと記載。これらは記事著者の説明である。

## 裏取り・注意点

- 公式READMEでもVulkan GPU、使用するモデル容量に応じたディスク、生成条件に応じたRAM・VRAMが必要とされ、本文のモデル取得手順や容量の一部を確認できる。一方、READMEのVRAM計画値は640×352・124フレームで2304 MiB、832×480・124フレームで3584 MiBなど条件ごとに異なるため、記事の「3GBで約5秒」を一般条件としては確認できない。記事に書かれた動作・効果は独立実測ではなく、実用性と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日・手順・著者の主張）：https://www.freedidi.com/26223.html
公式リポジトリ README（機能、モデル取得、実行条件、VRAM計画値）：https://github.com/nihui/h3-ncnn-vulkan

## 変更履歴

- 2026-12-05: 初回登録
