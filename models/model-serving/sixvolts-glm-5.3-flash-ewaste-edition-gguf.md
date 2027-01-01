---
name: "GLM-5.3-Flash e-waste edition GGUF"
genre: "model-serving"
url: "https://huggingface.co/SixVolts/GLM-5.3-Flash-ewaste-edition-GGUF"
flags: ["unverified"]
risk_notes: "投稿にあるQ2_K_XLの4K実行時112～116GiBという推算はモデルカード上で確認できない。カードが示すのはファイル容量104.4GiBと「128 GB unified memory」等の対象目安で、対象機での4K実行は未確認。"
model: "SixVolts/GLM-5.3-Flash-ewaste-edition-GGUF"
downloads: 22472
likes: 5
created: "2026-10-02"
updated: "2026-10-03"
license: "mit"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ren_ai_coach/status/2137671598106615890"]
fetched_at: "2027-01-01T17:50:35+00:00"
---

# GLM-5.3-Flash e-waste edition GGUF

## 出来ること

- GLM-5.3-FlashをGGUF形式で量子化したモデル。モデルカードは、古いハードウェアで動作しやすくする目的の量子化として説明している。Q2_K_XLはルーティングされたexpertをQ2_K、non-expertをQ5_Kで格納し、作者の表では最低品質の量子化として掲載されている。

## 目的・背景

- 作者は、古いCPUや前世代のデータセンターGPUではexpertのdequantizationがボトルネックになる場合があるとして、expertにK-quantsを用いる設計を説明している。性能・品質の評価値は作者による記述であり、独立した再測定ではない。

## 収録ファイル

- Q2_K_XLは104.4 GiB。vision tower用のmmproj F16ファイルは1.1 GBで、画像入力時に別途指定する。モデルカードのファイル表にはQ3_K_M、Q3_K_XL、Q4_K_XLも掲載されている。

## 実行条件

- モデルカードはQ2_K_XLの対象目安として128 GB unified memoryまたは24 GB GPU 5枚を挙げる。作者の記載では、このアーキテクチャで当時`-fa off`が必要。カードはmainline llama.cppの`glm5-next`形式で、2026年10月以降のllama.cppで読み込めるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにはllama.cppでの起動例として`llama-server -m GLM-5.3-Flash-Q3_K_M-00001-of-00004.gguf -sm layer -fit on -fa off -c 32768`を掲載。これはQ3_K_M用の例であり、Q2_K_XLのコマンド例ではない。Q2_K_XLを使う際は、配布ファイル名と分割構成に合わせて指定する必要がある。画像入力例では`--mmproj mmproj-GLM-5.3-Flash-F16.gguf`を追加する。

## 変更履歴

- 2027-01-01: 初回登録
