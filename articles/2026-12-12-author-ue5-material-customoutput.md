---
name: "[UE5] MaterialのCustomOutputの使い方"
genre: "article"
url: "https://zenn.dev/kta552/articles/ue-custom-output"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "記事の手順およびサンプルが記載のUE 5.8.4環境で再現するかは独立確認していない。CustomOutputを使う場合のアウトラインやリムライトへの応用は著者の提案であり、効果を実証した記述ではない。"
type: "article"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/ymt3d/status/2134666116157030702"]
fetched_at: "2026-12-20T19:34:03.009291+00:00"
---

# [UE5] MaterialのCustomOutputの使い方

## テーマ

- Unreal EngineのMaterialにプロジェクト独自のCustomOutputを追加する方法。

## 著者の主張

- 著者は、エンジン改造なしでUMaterialExpressionCustomOutputを継承したC++クラスを作成すると、Material Editorから独自のCustomRTOutputを使えると説明している。サンプルではMaterial側のColor値をLevel Blueprintで受け取り、ComputeShaderでRenderTargetへ書き込む。著者は、通常のMaterial出力とは別経路で値を出したいケースへの応用例として、Toon shadingのアウトラインやリムライト情報を挙げている。これらは著者が提示する用途案。

## 裏取り・注意点

- 記事はUE 5.8.4、Windows 11での執筆環境を記載し、継承クラスを作る手順を掲載している。Epic公式資料では、MaterialのCustom expressionが複数の入力と追加出力ピンを設定できることを確認できる。ただし、公式資料の確認対象はCustom Material Expressionであり、記事固有のUMaterialExpressionCustomOutput実装やBlueprintからComputeShaderへの受け渡し手順を検証したものではない。記事に掲載された手順とサンプルの再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://zenn.dev/kta552/articles/ue-custom-output
Epic公式 Custom Material Expressions: https://dev.epicgames.com/documentation/unreal-engine/custom-material-expressions-in-unreal-engine?lang=en-US

## 変更履歴

- 2026-12-20: 初回登録
