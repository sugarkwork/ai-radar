---
name: "ACE Music v1 Flash：在 ComfyUI 中开源生成歌曲"
genre: "article"
url: "https://comfyui-wiki.com/zh/news/2026-12-11-ace-music-v1-flash"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "記事のComfyUI手順は記事執筆者による説明で、独立した動作確認は未実施。記事内のベンチマーク値も記事および公式READMEの報告であり、独立実測ではない。記事の「INT8で8 GB」の説明は公式READMEの「8 GB GPU」記述と精度条件が一致するとは確認できず、公式インストール資料では8 GBモードにINT4言語モデルを使う説明がある。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/xuliang198241/status/2132181256809123853"]
fetched_at: "2026-12-26T23:32:45.465117+00:00"
---

# ACE Music v1 Flash：在 ComfyUI 中开源生成歌曲

## テーマ

- ACE Music v1 FlashをComfyUIで利用し、説明文と任意の歌詞から楽曲を生成する手順を紹介する記事。

## 著者の主張

- 記事は、最大10分・48 kHzステレオの楽曲生成、30言語の歌唱とインストゥルメンタル生成、ComfyUI対応を紹介している。また、説明文・歌詞を入力し、最大時間を指定して生成する流れと、ABC記譜法による旋律・和音の計画を任意で利用する手順を説明している。記事に記載された生成速度・ベンチマーク値は記事およびプロジェクト側の報告として扱う。

## 裏取り・注意点

- 記事の公開日はページ上で2026年12月11日と確認。公式ACE-Music READMEも、説明文と任意の歌詞から最大10分・48 kHzステレオの曲を生成し、30言語またはインストゥルメンタルに対応すると記載している。READMEはコードをApache License 2.0、Flashの重みを別のACE Music v1 Flash Community License Agreementとして区別している。ComfyUIの具体的な配置・操作手順は記事の記述として紹介し、独立した動作確認済みとはしていない。READMEの8 GB対応という記載だけでは記事のINT8で8 GBという精度条件を裏付けない。公式READMEの日本語版リンクは確認できたが、生成機能における日本語の対応範囲はこの記事とREADMEの確認範囲では個別に特定していない。

対応言語: プロジェクトREADMEは楽曲の歌唱について30言語に対応すると記載。言語名の完全な一覧は今回確認したREADME本文の範囲では確認できず。（出典: https://github.com/ACE-Music/ACE-Music-V1-Flash）
日本語対応: READMEに日本語版へのリンクがあるが、これはREADMEの翻訳であり、生成機能が日本語入力・歌唱に対応するかを示す根拠とは区別。記事は中国語を含む30言語と述べるが、今回確認した一次資料では日本語の明示的な対応記述を確認できなかった。（出典: https://github.com/ACE-Music/ACE-Music-V1-Flash）

## 出典

- 記事本文・公開日：[ComfyUI Wiki](https://comfyui-wiki.com/zh/news/2026-12-11-ace-music-v1-flash)。機能・対応言語・ハードウェア・コードと重みのライセンス：[ACE-Music公式README](https://github.com/ACE-Music/ACE-Music-V1-Flash)。公式ComfyUIテンプレート：[Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/audio_ace_music_flash_yue2.json)。

## 変更履歴

- 2026-12-26: 初回登録
