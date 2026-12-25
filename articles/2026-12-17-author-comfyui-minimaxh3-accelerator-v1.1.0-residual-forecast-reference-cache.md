---
name: "ComfyUI-MiniMaxH3-Accelerator v1.1.0：Residual ForecastとReference Cacheの仕組み・設定・作者計測"
genre: "video-gen"
url: "https://make-profit.net/2026/12/17/genai-lab-214-comfyui-minimax-h3-accelerator-v1-1-0-dec-16-skolastick-mit-residual-forecast-skip-steps-extrapolate-residual-reference-cache-4bit-rtx-3090-ti-ref2va-video-reference-769-9s-to-239-9s-3-2/"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "性能値と画質・音声類似度は作者による測定・報告で、独立した再測定ではない。READMEは測定条件を示すが各設定1回の計測としており、記事も連続窓のStock H3値は別回のため概算と記載している。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Phantom_202601/status/2133311727446217064"]
fetched_at: "2026-12-25T17:42:32.471892+00:00"
---

# ComfyUI-MiniMaxH3-Accelerator v1.1.0：Residual ForecastとReference Cacheの仕組み・設定・作者計測

## テーマ

- MiniMax H3向けComfyUIノードMiniMax H3 Accelerator v1.1.0の使い方と仕組みを解説する記事。Residual Forecastは過去のstepから映像・音声の更新を別々に予測して一部のモデル呼び出しを省き、Reference Cacheは参照画像・動画・音声の計算を再利用する。

## 著者の主張

- 記事は、MODEL線にノードを挿し、LoRAなどのモデルパッチの後ろに配置して、出力をguiderまたはsamplerおよび必要なschedulerへ接続する手順を説明。Balanced、Max Speed、Reference Cache Onlyの設定も紹介する。記事が引用する作者計測では、RTX 3090 TiでRef2VA動画参照の20 stepがStock H3の769.9秒からMax Speedの239.9秒となり、3.21倍。T2V 20 stepは1.81倍。これらは配布作者の報告値として扱う。

## 裏取り・注意点

- 公式リポジトリREADMEでも、Residual Forecastが映像・音声の更新を予測してモデル呼び出しを省くこと、Reference Cacheが参照の計算を再利用すること、ComfyUIへのインストールとノード接続手順を確認。Reference CacheにはCUDAとComfy Kitchenが必要で、利用できない場合Reference Cache Onlyは効果がなく、テキストのみの入力にもキャッシュ効果はない。6 step以下のスケジュールでは全stepを実行する。README掲載の比較もRTX 3090 Tiでの作者計測で、各設定はウォームアップ後に1回。記事は未実測と明記し、生成結果の画像・音声が変わることも記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://make-profit.net/2026/12/17/genai-lab-214-comfyui-minimax-h3-accelerator-v1-1-0-dec-16-skolastick-mit-residual-forecast-skip-steps-extrapolate-residual-reference-cache-4bit-rtx-3090-ti-ref2va-video-reference-769-9s-to-239-9s-3-2/
作者の公式GitHubリポジトリREADME: https://github.com/skolastick/ComfyUI-MiniMaxH3-Accelerator

## 変更履歴

- 2026-12-25: 初回登録
