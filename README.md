# mugenshobo

無間書房（熊本発の文芸同人サークル）の公式 Web サイト用の静的コンテンツを置いたリポジトリです。

## 公開URL

- https://mugenshobo.com（リポジトリ直下の `CNAME` に記載のカスタムドメイン。GitHub リポジトリは GitHub Pages 有効）

GitHub Pages のデフォルト URL（`https://<ユーザー名>.github.io/<リポジトリ名>/`）でも配信される可能性がありますが、このリポジトリ内からその URL は確認できません。

## 主な機能

サイト（`index.html`）は次の構成です。

- **トップ**: サークル名・紹介文（アンカー付きヘッダーから各セクションへ移動）
- **刊行物**: 刊行物の表紙画像と、[BOOTH](https://mugenshobo.booth.pm/items/1636671) 上の商品ページへのリンク
- **同人**: メンバー「あとーす」のプロフィール画像と、X（旧 Twitter）アカウントへのリンク
- **連絡**: 問い合わせ用メールアドレス（`info@mugenshobo.com`）

見た目は `style.css` で定義されています（フルスクリーンのヒーロー画像・アニメーション付きグラデーション、レスポンシブ向けのメディアクエリなど）。

## 使い方

一般利用者向けには、上記の公開 URL をブラウザで開いて閲覧します。更新作業は HTML・CSS・`src/` 内の画像を編集し、GitHub Pages の配信元ブランチ（通常は `main`）へ反映します。

## ローカルでの動かし方

ビルドツールや `package.json` は含まれていません。静的ファイルのまま配信できます。

1. リポジトリを clone する。

```bash
git clone https://github.com/ATOHSaaa/mugenshobo.git
cd mugenshobo
```

2. 次のいずれかでプレビューする。

- ブラウザで `index.html` を直接開く
- 簡易 HTTP サーバーを使う（例: Python 3 が入っている環境）

```bash
python3 -m http.server 8000
```

ブラウザで http://localhost:8000 を開く。

## 使っている技術

- HTML5
- CSS3（Google Fonts の [BIZ UDPMincho](https://fonts.google.com/specimen/BIZ+UDPMincho) を利用）
- 画像アセット（`src/`）

## 作者

伊藤祥太（あとーす）

- https://atohs.me
- X: [@atohsaaa](https://x.com/atohsaaa)