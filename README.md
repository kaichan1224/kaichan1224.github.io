# Kai’s ポートフォリオ

ゲームプログラマ kaichan1224 のポートフォリオです。Unity のゲーム、Kaichan Studio の iOS アプリ、OSS「GameMind」を紹介しています。配色は Kaichan Studio サポートサイト（/support）と共通です。

公開ページ: <https://kaichan1224.github.io/>

## Preview locally

From this directory, run:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000` in a browser. This serves `index.html` as a webpage with its stylesheet and images. Opening the repository's `.html` file view on GitHub shows source code; a rendered page requires an HTTP host.

## Structure

```text
index.html              Page content and semantics
styles.css              Layout, colors, and responsive styling
assets/images/          Game previews
```

アプリのアイコンとファビコンは同じドメインのサポートサイト（`/support/`、別リポジトリ `kaichan1224/support`）から読み込みます。ローカルで確認するときは、そのリポジトリを `support/` として並べて配信してください。広告配信・解析スクリプトは有効にしていません。
