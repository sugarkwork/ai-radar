---
name: "Silent Acting H3"
genre: "video-gen"
url: "https://huggingface.co/SOLRICKS/Silent-Acting-MiniMax-H3"
model: "SOLRICKS/Silent-Acting-MiniMax-H3"
license: "other"
flags: ["unverified"]
risk_notes: "配布ページはゲート付き。ファイルへのアクセスには条件への同意が必要。手動承認の具体的な運用は公開画面では確認できない。元投稿はEUのみを挙げているが、MiniMax公式ライセンスの除外地域はEU、英国、韓国、米国。これらの地域での利用には別途ライセンスの確認が必要。"
downloads: 342
likes: 23
created: "2026-12-16"
updated: "2026-12-17"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/superfang119/status/2133484846655611334"]
fetched_at: "2026-12-25T05:40:00Z"
---

# Silent Acting H3

## 出来ること

- MiniMax H3向けのモーションLoRA。作者は、自然な視線、まばたき、微細な表情を保ちながら、発話に似た唇・顎の動きを抑える用途を説明している。聞き手のアップ、静かなリアクション、表情を見せる接写が想定用途。効果はプロンプト、参照画像、シード、生成設定によって変わり、唇の動きや発話が残る場合がある。[モデルカード](https://huggingface.co/SOLRICKS/Silent-Acting-MiniMax-H3)

## 目的・背景

- 無台詞の動画で生じる発話風の顔の動きを抑えることが目的。作者はI2VのLoRA有無の比較を掲載しており、左がOFF、右がON、音声はOFF側のものと説明している。掲載例は作者提供の生成例。

## 収録ファイル

- Silent_Acting_H3_v1.safetensors、README.md、LICENSE、NOTICE、gallery等。ファイル一覧では重みは596 MBと表示される。学習設定はMiniMax H3 FL2VA、Video only、Rank 32 / Alpha 32、BF16、1,500 steps、69 epochsとモデルカードに記載。

## 実行条件

- MiniMax H3用アダプター。作者はComfyUIでテストしたと記載し、I2VとT2Vを推奨対象としている。ゲート付き配布で、Hugging Faceへのログインと条件への同意が必要。MiniMax H3 Community LicenseとAcceptable Use Policy、地域制限が適用される。公式ライセンスではEU、英国、韓国、米国が除外地域。GPUメモリ等の最低要件はモデルカードに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 利用条件を確認して重みを取得し、MiniMax H3の生成ワークフローでLoRAを適用する。作者はI2V・T2Vとも強度1.4から始め、ショットに合わせて1.0〜1.4で調整する方法を推奨。トリガー語は不要で、希望する視線、表情、ジェスチャーを通常のプロンプトに記述する。比較する際は同じ入力とシードでLoRAの有無や強度を変えると差を確認しやすい。

## 変更履歴

- 2026-12-25: 初回登録
