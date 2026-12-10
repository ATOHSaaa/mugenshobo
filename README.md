# mugenshobo

無間書房の Web サイトです（GitHub リポジトリの説明どおり）。熊本発の文芸同人サークル「無間書房」の紹介・刊行物・連絡先を載せた静的サイトのソースを置いています。

## 公開URL・デモ

| URL | 状態（2026-12-10 時点で `curl` 確認） |
| --- | --- |
| **https://mugenshobo.com/** | HTTP 200（GitHub Pages、`CNAME` および Pages API の `html_url` と一致） |
| https://atohsaaa.github.io/mugenshobo/ | HTTP 301 → `https://mugenshobo.com/`（カスタムドメインへリダイレクト） |

GitHub Pages の設定（`gh api repos/ATOHSaaa/mugenshobo/pages`）:

- 配信元: ブランチ `main`、パス `/`
- カスタムドメイン: `mugenshobo.com`
- HTTPS 強制: 有効

閲覧時は **https://mugenshobo.com/** を使うのがよいです。

## 主な機能

サイト（`index.html`）の構成:

- **トップ**: サークル名・紹介文。ヘッダーから各セクション（`#works` / `#member` / `#contact`）へジャンプ
- **刊行物**: 表紙画像（`src/lazurite6.jpeg`）と [BOOTH の商品ページ](https://mugenshobo.booth.pm/items/1636671) へのリンク
- **同人**: メンバー「あとーす」の画像（`src/atohs.jpg`）と X アカウントへのリンク
- **連絡**: `info@mugenshobo.com`

スタイルは `style.css`（ヒーロー背景 `src/cover.jpeg`、グラデーションアニメーション、幅 600px 以下のレスポンシブ調整など）。

## 使い方

- **閲覧**: 上記の公開 URL をブラウザで開く
- **更新**: `index.html`・`style.css`・`src/` の画像を編集し、`main` に push すると GitHub Pages に反映される（Pages の配信元は `main` / `/`）

## ローカルでの動かし方

ビルド手順や `package.json` はありません。

```bash
git clone https://github.com/ATOHSaaa/mugenshobo.git
cd mugenshobo
```

プレビュー:

- `index.html` をブラウザで直接開く、または
- 簡易 HTTP サーバー（例）:

```bash
python3 -m http.server 8000
```

http://localhost:8000 を開く。

## 使っている技術

- HTML / CSS
- [Google Fonts — BIZ UDPMincho](https://fonts.google.com/specimen/BIZ+UDPMincho)（見出し `h2`）
- GitHub Pages（カスタムドメイン `mugenshobo.com`）

## 作者

伊藤祥太（あとーす）

- https://atohs.me
- X: [@atohsaaa](https://x.com/atohsaaa)