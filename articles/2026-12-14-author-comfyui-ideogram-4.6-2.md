---
name: "ComfyUI×Ideogram 4.6で日本語指示による画像編集を行う2段階ワークフロー"
genre: "article"
url: "https://note.com/ai_hakase/n/n55076666c6ae"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "記事内で紹介されるComfyUIワークフローとRunpodテンプレートの具体的な設定・配布物は会員向け部分にあり、公開範囲では確認できない。Snapbackの効果や記事の作例は作者の説明であり、独立した再現・実測は未確認。記事が紹介するIdeogram 4.6の重みは公式README上でゲート付きで、利用にはHugging Faceでのライセンス同意と認証が必要。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132619502093246515"]
fetched_at: "2026-12-26T12:52:08.774574+00:00"
---

# ComfyUI×Ideogram 4.6で日本語指示による画像編集を行う2段階ワークフロー

## テーマ

- ComfyUIでIdeogram 4.6 devを使い、画像への日本語の編集指示をGemma 4 12Bで公式形式のJSONに変換するという、作者紹介の2段階ワークフロー。記事はSnapbackによる編集対象外画素の復元も組み合わせる構成を説明している。

## 著者の主張

- 作者は、服や背景など指定箇所を編集し、Snapbackで変更されていない画素を元画像に戻すことで、連続編集時の崩れを抑えられると説明。記事内では作例、ベンチマーク順位、モデルの仕様や利用条件にも言及しているが、効果や作例の品質に関する記述は作者の報告として扱う。

## 裏取り・注意点

- 記事の公開日は2026-12-14。記事の公開範囲にはワークフローの全手順や設定は含まれず、実際の配布・起動手順は会員向けと記載されている。Ideogram公式GitHub READMEでは、Ideogram 4.6 devを画像生成・編集モデルと説明し、編集画像を次の入力にして反復編集できること、重みのダウンロードにHugging Faceでのライセンス同意と認証が必要なことを確認した。記事のSnapback、Gemma設定、作例の再現性や効果は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://note.com/ai_hakase/n/n55076666c6ae
公式README: https://github.com/ideogram-oss/ideogram4.6

## 変更履歴

- 2026-12-26: 初回登録
