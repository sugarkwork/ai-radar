---
name: "ComfyUI-Mie-Tela 0.19.4〜0.20.1の更新内容とV2ワークフロー例"
genre: "article"
url: "https://make-profit.net/2026/12/17/genai-lab-217-comfyui-mie-tela-0-19-4-to-0-20-1-dec-16-tela-0-5-22-default-runtime-guidance-settings-v2-cfg-negative-slg-gpu-limit-text-refiner-host-taeh3-native-preview-0-20-1-ten-workflows-ideogram/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "記事は当方未実測と明記している。記載された各ワークフローや手順の実用性・再現性は未確認。記事の対象版は0.19.4〜0.20.1で、参照した公式READMEは後続版の現行内容を含むため、後続版の説明を対象版の独立した動作証明とは扱わない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Phantom_202601/status/2133318835554128057"]
fetched_at: "2026-12-25T17:33:35.742075+00:00"
---

# ComfyUI-Mie-Tela 0.19.4〜0.20.1の更新内容とV2ワークフロー例

## テーマ

- ComfyUI-Mie-Telaの0.19.4、0.19.5、0.20.1で追加・変更された設定とワークフロー例。記事はGuidance Settings V2、GPU Limit、Text RefinerのRAM配置、TAEH3 Nativeプレビュー、Ideogram 4.6・RelayVSR・SeedVR2・FastH3 Omni・Viggle Remakeの例、およびlatentの保存・再開を扱う。

## 著者の主張

- 著者によると、0.19.4ではTela 0.5.22が新規導入時の既定となり、V2サンプラにGuidance Settingsを接続するとCFG・負プロンプト・guidance段・SLGを利用できる。0.20.1では5モデル向けのワークフロー例10本が追加されたという。保存・再開の例では、出力されたvideo/audio latentをComfyUIのinputへコピーし、先行区間のノードをミュートして次の区間を実行する手順を説明している。記事には著者自身の未実測との記載がある。

## 裏取り・注意点

- 記事本文で各設定値とノード接続、保存・再開手順を確認できる。公式リポジトリのREADMEにもV2サンプラやIdeogram、Viggle、アップスケーラ、latentの保存・再開に関する機能・案内がある。一方、確認したREADMEは後続版の現行内容を含み、記事対象版の全設定や各サンプルの動作を個別に裏付ける資料ではない。記載された結果や再現性は独立確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://make-profit.net/2026/12/17/genai-lab-217-comfyui-mie-tela-0-19-4-to-0-20-1-dec-16-tela-0-5-22-default-runtime-guidance-settings-v2-cfg-negative-slg-gpu-limit-text-refiner-host-taeh3-native-preview-0-20-1-ten-workflows-ideogram/
公式リポジトリREADME: https://github.com/MieMieeeee/ComfyUI-Mie-Tela

## 変更履歴

- 2026-12-25: 初回登録
