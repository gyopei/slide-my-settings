---
theme: default
title: スライドは Markdown で書けばいい
colorSchema: light
htmlAttrs:
  lang: ja
fonts:
  sans: M PLUS Rounded 1c
  mono: JetBrains Mono
  weights: '400,700'
transition: fade
mdc: true
canvasWidth: 800
drawings:
  persist: false
layout: cover
---

# スライドは Markdown で書けばいい

Slidev 入門 · 社内勉強会 2026/11

---
layout: statement
---

# PowerPoint で 1 枚直すのに 5 分かかっていた

<!--
フォントずれ、位置合わせ、コードの貼り付け。中身以外の作業が多い。
-->

---

# `---` で区切るだけで 1 枚になる

```md
# 1 枚目のタイトル

本文

---

# 2 枚目のタイトル
```

<!--
headmatter でテーマやフォントをまとめて決められる話もここで。
-->

---

# コードは書いたままハイライトされる

```ts {2-3}
export function greet(name: string) {
  const message = `こんにちは、${name}`
  console.log(message)
}
```

<!--
行番号指定で注目させたい行だけ強調できる。
-->

---
layout: two-cols-header
---

# 見た目の調整は CSS 1 ファイルで済む

::left::

### PowerPoint

- スライドごとに手で直す
- 差分が見えない

::right::

### Slidev

- `style.css` を直せば全体に効く
- Git でレビューできる

---
layout: center
class: text-center
---

# まず 1 本、次の勉強会で使ってみてください

`npm init slidev@latest`
