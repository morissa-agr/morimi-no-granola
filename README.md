# MORIMI-NO Granola — 公式サイト

手作りグラノーラ「MORIMI-NO Granola」のブランドサイト兼販売ページ。
このリポジトリがサイトの正本（原本）。編集はこのリポジトリに対して行い、公開サイトはここから生成される。

## 構成

- `index.html` — サイト本体（1ファイル完結。画像はファイル内に埋め込み済み）

## 公開方法

GitHub Pages を使う（無料）。

1. リポジトリの Settings → Pages
2. Source を「Deploy from a branch」、ブランチは `main` / ルート（`/`）に設定
3. 公開URLは `https://morissa-agr.github.io/morimi-no-granola/` になる

以後は `main` に push するたびに自動で公開側へ反映される。

## 販売について

- 決済は Stripe Payment Links を使う（B案で確定、2026-11-29）。
- Stripeで決済リンクを発行したら、`index.html` 内の購入ボタンのプレースホルダをそのURLに差し替える。
- サイト側では個人情報・決済情報を保持しない。

## 未確定・準備中の項目

- 商品価格・内容量
- 商品・パッケージの実物写真（現在はイメージ写真）
- Instagram ID
- 送料の金額（発送はクリックポスト想定、全国一律・複数購入でも送料1件分の方針）
- 特定商取引法に基づく表記の各項目（販売者情報）
