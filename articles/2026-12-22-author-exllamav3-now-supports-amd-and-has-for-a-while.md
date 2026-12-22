---
name: "ExLlamaV3 now supports AMD (and has for a while)"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yqurqz/exllamav3_now_supports_amd_and_has_for_a_while/"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "ベンチマーク値は投稿内の報告であり、独立した再現確認はしていない。投稿はRDNA4の測定条件の一部を記載しているが、全条件の検証や他環境での再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2135340255670616292"]
fetched_at: "2026-12-22T19:05:14.812749+00:00"
---

# ExLlamaV3 now supports AMD (and has for a while)

## テーマ

- ExLlamaV3のAMD GPU対応状況と、投稿者が掲載したRDNA4環境の性能値をまとめたReddit記事。

## 著者の主張

- 投稿者はRDNA3/RDNA4を主な対象、RDNA1/RDNA2を対応対象として挙げ、Strix Halo (gfx1151) は範囲内だが未検証、CDNA/Instinctは非対応と説明している。MTP、マルチGPU（layer splitとtensor parallel）、MoEのCPU expert offloadも利用可能と記載。Qwen4-35B-A3Bについて、Release buildではR9700 32GB・5.13bpwでdecode 91.3 tok/s、MTP時193.8 tok/s、RX 9060 XT 16GB・2.65bpwで64.2 tok/sと報告。記事ではdecodeをcontext 0で測定したとし、RX 9060 XTのrelease行は16GBに収めるためcacheとchunk sizeを小さくしたとも注記している。

## 裏取り・注意点

- 公式READMEはAMD ROCm対応をLinux上のRDNA (gfx10)以降とし、wave32要件によりCDNA/Instinctは非対応と説明。AMD向けprebuilt wheelの導入例と、PyTorch/ROCmのバージョンをwheelに合わせる条件も掲載されている。投稿中のベンチマーク値は投稿者の報告として扱い、独立実測済みの値とは区別する。READMEの確認範囲では投稿の各GPU別ベンチマーク値やStrix Haloの動作を裏付ける記載は確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://www.reddit.com/r/LocalLLaMA/comments/1yqurqz/exllamav3_now_supports_amd_and_has_for_a_while/
公式README: https://github.com/turboderp-org/exllamav3

## 変更履歴

- 2026-12-22: 初回登録
