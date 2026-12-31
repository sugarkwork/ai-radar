---
name: "Nuke用ノード FractalNoiseの機能と導入手順"
genre: "article"
url: "https://vfx-desk.com/articles/nukepedia-fractalnoise"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "After Effectsと同じ単位・初期値という説明は作者の記述。設定をそろえた際の出力一致は資料に記載がなく未確認。配布物の取得や実機での動作確認は行っていない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/VFXDESK/status/2138081023435100253"]
fetched_at: "2026-12-31T08:50:10.311541+00:00"
---

# Nuke用ノード FractalNoiseの機能と導入手順

## テーマ

- Nuke用ノードFractalNoiseの機能、素材への重ね方、導入手順を紹介する記事。17種のフラクタルと4種のノイズを選べ、EvolutionのアニメーションとCycle Evolutionで模様を動かしてループできると説明している。

## 著者の主張

- 記事は、項目の単位と初期値がAfter EffectsのFractal Noiseにそろえてあると紹介。src入力に画像をつなぐとそのフォーマットでノイズを描画して重ね、mask入力で適用範囲を制限できる。対応環境はNuke 16.0以降のWindowsで、作者はNuke 16.0と17.1で試したと記載。GPUのBlinkScriptまたはCPUで動作するとしている。導入は、ZIP内のgizmosフォルダを自分の.nukeフォルダへコピーし、作者のノードを初めて使う場合はinit.pyへ nuke.pluginAddPath('./gizmos/dt48plus') を追加してNukeを再起動する手順。ライセンス説明では個人・学校・商用利用を無償で認める一方、配布ファイルの再配布、販売、無断改変公開などを制限している。これらは記事および作者の掲載説明に基づく。

## 裏取り・注意点

- NukepediaのFractalNoise掲載ページで、作者Ilhan Turan、初回掲載日2026-12-18、Nuke 16.0以降、Windows対応、17種のフラクタル・4種のノイズ、Cycle Evolution、導入手順、dt48plus Freeware Licenceを確認。掲載ページはダウンロードにサインインまたは登録が必要と表示している。記事は2026-12-21公開。After Effectsとの単位・初期値の一致は掲載者の説明として扱い、出力が一致することまでは確認できていない。配布物を取得しておらず、実機での動作も未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日・機能説明・導入手順）: https://vfx-desk.com/articles/nukepedia-fractalnoise
作者の配布掲載ページ（機能・対応環境・ライセンス・ダウンロード条件）: https://www.nukepedia.com/tools/gizmos/draw/fractalnoise/

## 変更履歴

- 2026-12-31: 初回登録
