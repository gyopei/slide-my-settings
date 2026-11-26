# slidev-my-settings

Slidev の設定と書き方を決めて試すための場所。執筆ルール本体は [CLAUDE.md](./CLAUDE.md)。

## 使い方

```sh
npm run dev          # slides.md を開く
npm run dev:seriph   # 同じ内容を seriph で
npm run dev:apple    # 同じ内容を apple-basic で
npm run dev:slop     # 反面教師（AI っぽいスライド）
npm run shot         # out/slides/*.png に書き出して目視確認
npm run shot:all     # 反面教師も書き出し
```

## 決めたこと

想定は社内勉強会・LT。落ち着いているがカジュアルな見た目にする。

| 項目 | 選択 | 理由 |
| --- | --- | --- |
| テーマ | `default`（公式） | 明朝前提の seriph は勉強会には硬い。antfu 本人と同じく default + 自前 `style.css` の型に乗る |
| フォント | M PLUS Rounded 1c（全体）、JetBrains Mono（コード） | Zen Maru Gothic / M PLUS Rounded 1c / Zen Kaku Gothic New / M PLUS 2 を比較。Zen 系はカタカナが詰まらず間延びする。M PLUS Rounded 1c が丸ゴシックで親しみやすく、字間も均一 |
| アクセント色 | `#2f7d79`（青緑）1 色 | 見出しの左線・太字・インラインコード背景だけに使う |
| 文字サイズ | `canvasWidth: 800`、コード 16px | 既定だと和文もコード（12px）も後ろの席から読めない |
| 改行 | `htmlAttrs.lang: ja` + `word-break: auto-phrase` | 和文見出しが語の途中で折れるのを防ぐ。`lang=ja` がないと効かない |
| 締め | `end` を使わず `center` | 組み込みの `end` は黒背景で浮く |

## 調べたこと（巨人の型）

**スライドの書き方**

- アサーション・エビデンス（Michael Alley）: タイトルを主張文にし、本文はその証拠（図・数字）にする。トピック名 + 箇条書きより理解・記憶に優れるという研究がある
- Presentation Zen（Garr Reynolds）: 余白を残し、スライドは話し手の補助にとどめる。読ませる文章は配布資料へ
- Martin Fowler「Slide principles」: スライドは話を補う視覚チャネルで、話し手の代わりではない
- 大学の発表ガイド類（NIU など）: 1 項目 2〜3 行まで、段落は置かない、文字を減らすぶん枚数を増やす

**Slidev 側**

- 公式テーマは default / seriph / apple-basic / bricks / shibainu の 5 つ。落ち着いた方向なら前 3 つ
- antfu（Slidev 作者）本人の登壇資料は `theme:` を指定せず default + 自前の `style.css` / UnoCSS で調整している。テーマに頼るより「薄いテーマ + 自分の CSS」が作者自身の型
- 公式の AI 向け skill がある: `npx skills add slidevjs/slidev`。中身は機能リファレンス（構文・レイアウト・アニメーション）で、書き方の好みは含まない → それを補うのがこのリポジトリの CLAUDE.md
- dev サーバーに MCP がある: `claude mcp add --transport http slidev http://localhost:3030/__mcp`

**コミュニティテーマで気になったもの**（未検証）

- `slidev-theme-academic` / `slidev-theme-scholarly`: 学術発表向けで落ち着いている
- `slidev-theme-pixel`: 白黒 + 等幅のタイポグラフィ寄り
- `slidev-theme-takahashi`: 高橋メソッド

## 出典

- [Slidev: Work with AI](https://sli.dev/guide/work-with-ai)
- [Slidev Themes Gallery](https://sli.dev/resources/theme-gallery)（一覧は [themes.ts](https://github.com/slidevjs/slidev/blob/main/docs/.vitepress/themes.ts)）
- [antfu/talks](https://github.com/antfu/talks)（例: `2025-10-09/src/slides.md`, `style.css`）
- [Martin Fowler: Principles for effective slides](https://martinfowler.com/articles/never-send-slides/slide-principles.html)
- [NIU: Designing Effective Presentation Materials](https://www.niu.edu/Presentations/design/index.shtml)
- [MIT CommLab: Slide Design](https://mitcommlab.mit.edu/aeroastro/commkit/slide-design/)
