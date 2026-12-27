---
name: "VoxPopuli"
genre: "link-asset"
url: "https://huggingface.co/datasets/facebook/voxpopuli"
pricing: "unknown"
pricing_detail: "公式ページで料金の記載を確認できず。"
signup_required: false
flags: ["unverified"]
risk_notes: "料金の記載は確認できず。元音声については欧州議会の法的告知も参照するよう公式カードが案内している。"
type: "link"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131318030990991568"]
fetched_at: "2026-12-27T19:24:48.498185+00:00"
---

# VoxPopuli

## 目的

- 多言語音声コーパス。公式データセットカードは、音声表現学習、半教師あり学習、解釈、および自動音声認識（ASR）の学習に利用できると説明している。

## 何ができるか

- 欧州議会の2009〜2020年のイベント録音を元にした、18言語の書き起こし付きデータを含む。音声を入力してテキストに書き起こすASRモデルの学習に使える。データの一部には非母語話者の英語音声も含まれる。カードはCC0と記載しているが、元音声については欧州議会の法的告知も参照するよう案内している。

対応言語: 書き起こし付きデータは18言語（英語、ドイツ語、フランス語、スペイン語、ポーランド語、イタリア語、ルーマニア語、ハンガリー語、チェコ語、オランダ語、フィンランド語、クロアチア語、スロバキア語、スロベニア語、エストニア語、リトアニア語ほか）。これはデータセットの収録言語であり、任意のモデルの対応言語を保証しない。（出典: https://huggingface.co/datasets/facebook/voxpopuli）
日本語対応: 日本語の書き起こしデータは公式カード記載の18言語に含まれず、データセットの収録対象として確認できない。（出典: https://huggingface.co/datasets/facebook/voxpopuli）
素材ライセンス: VoxPopuliデータセットはCC0（版の明記なし）として配布するとデータセットカードに記載。配布元が参照する欧州議会の原データ法的告知は閲覧時に確認できず、原データへの適用範囲は未確認。fetched_at: 2026-12-28（出典: https://huggingface.co/datasets/facebook/voxpopuli）
商用利用: データセットカードはCC0と記載しているが、原データの欧州議会法的告知を確認できなかったため、収録音声を含む素材全体の商用利用可否は断定できない。CC0記載は素材の再配布条件を含むが、原データに対する条件は未確認。fetched_at: 2026-12-28（出典: https://huggingface.co/datasets/facebook/voxpopuli）
クレジット表記: 確認できず。CC0の記載はあるが、配布元ページにクレジット掲載または許諾文同梱の指定を確認できなかった。fetched_at: 2026-12-28（出典: https://huggingface.co/datasets/facebook/voxpopuli）
対応ファイル形式: Hugging Face掲載の変換データ形式はParquet。公式GitHubの配布手順では音声出力をOgg Vorbis（.ogg）、マニフェストをTSV（.tsv）と記載。各形式の版指定なし。fetched_at: 2026-12-28（出典: https://github.com/facebookresearch/voxpopuli）

## 料金

- 公式ページで料金は確認できず。

## 登録の要否

- 公開データセットの閲覧・利用にアカウント登録は不要。

## 変更履歴

- 2026-12-27: 初回登録
