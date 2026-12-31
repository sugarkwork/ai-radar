---
name: "Eri Dervishi：Godot自然场景的迭代式渲染检查"
genre: "article"
url: "https://x.com/eridots/status/2137648192338428291"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "作者对场景制作和迭代流程的描述未独立验证；帖子未提供工程文件、着色器代码或可复现步骤。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138213519350964384"]
fetched_at: "2026-12-31T00:52:52.827433+00:00"
---

# Eri Dervishi：Godot自然场景的迭代式渲染检查

## テーマ

- Godot自然场景的画面迭代：通过放大检查局部问题、修改网格或着色器，并检查运动时的草叶闪烁。

## 著者の主張

- 作者Eri Dervishi称自己使用Astra 6.3的持久模式反复打磨Godot场景特写：每次渲染后放大到200%，指出最明显的问题，修正网格或着色器，并检查运动中的闪烁。作者称草、花和鹿大多为自制，地面和岩石使用了Poly Haven扫描素材。以上为作者陈述，未独立验证。

## 裏取り・注意点

- Godot官方《Making trees》文档提供了植被风动的具体参考做法：用顶点颜色控制摆动强度，在空间着色器中结合顶点位置与TIME计算摆动，并可用alpha预通道、双面渲染和透射颜色处理叶片。文档说明这些设置的预期用途，但不验证该作者场景的实现或效果。作者帖子未提供项目文件、着色器代码或完整复现步骤；因此将其作为迭代检查流程的作者报告收录，实际效果与复现性未确认。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者原帖：https://x.com/eridots/status/2137648192338428291
Godot官方文档《Making trees》：https://docs.godotengine.org/en/stable/tutorials/shaders/making_trees.html

## 変更履歴

- 2026-12-31: 初回登録
