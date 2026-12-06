# sakurak02.github.io

共通ドメイン直下の案内ページとrobots.txtを管理する、小さな静的サイトです。

- 案内ページ：<https://sakurak02.github.io/>
- robots.txt：<https://sakurak02.github.io/robots.txt>
- 既存の各サイトは、それぞれのリポジトリ・公開処理で引き続き管理します。

## 構成

```text
index.html   公開8サイトへのリンクのみを載せた案内ページ
robots.txt   全パスのクロールを許可し、正常なサイトマップを案内
.nojekyll    HTML・テキストをそのまま公開するための空ファイル
README.md    管理・更新手順（このファイル）
```

外部ライブラリ・JavaScript・外部フォント・独自のビルド処理は使いません。
各サイトのHTML・画像・学習データを、このリポジトリへコピーしません。

## GitHub Pagesの公開設定

GitHubのリポジトリ画面で **Settings → Pages → Build and deployment** を開きます。

- Source：**Deploy from a branch**
- Branch：**main**
- Folder：**/ (root)**
- Custom domain：**未設定**

`main`へpushするとGitHub Pagesの標準処理で自動公開されます。
公開結果はリポジトリのActionsとSettings → Pagesで確認できます。
DNS・CNAME・既存サイトの公開設定は変更しません。独自のActionsワークフローも追加しません。

## 日々の記事・学習記録・教材の更新

このリポジトリの更新は不要です。
従来どおり各サイトのリポジトリを更新してください。
サイトマップのURLが変わらなければ、robots.txtの更新も不要です。

## 新しいサイトが増えたとき

1. 新サイトを公開し、トップページがHTTP 200で開けることを確認します。
2. サイトマップがHTTP 200で取得でき、UTF-8の正しいXMLであることを確認します。
3. サイトマップの掲載URLが正しく、意図しない旧URL・リンク切れ・別サイトのURLがないか確認します。
4. `index.html`の一覧に新サイトへのリンクを追加します。
5. 正常なサイトマップがある場合は、`robots.txt`の末尾に次の形式で1行追加します。

   ```text
   Sitemap: https://sakurak02.github.io/新サイト名/sitemap.xml
   ```

6. Commitして`main`へpushし、公開成功とrobots.txt・新しいリンクを確認します。

サイトマップのないサイトも、案内ページには追加できます。
Sitemap行がないことはクロール禁止を意味しません。
同じサイトマップの重複登録や、記事追加のたびのSitemap行追加は不要です。

## robots.txtを変更するときの注意

`User-agent: *`と空の`Disallow:`で、すべてのクローラーに対して禁止パスを設けない構成です。
このファイルは同じホストの全サイトに適用されます。`Disallow: /`などの禁止ルールや、特定ボット専用ルール、Crawl-delayは追加しないでください。
各サブディレクトリのrobots.txtは、ホスト直下のrobots.txtの代わりにはなりません。

初回の参照対象は、正常性を確認した次の6サイトです。

- math-study-log
- physics-study-log
- denken-study-log
- literature-in-brief
- quiet-museum
- some-clouds

`math-doors`は旧URL混在・リンク切れの修正後、`kokumo-comics`はサイトマップ設置・検証後に参照を追加します。
この2サイトもクロールは禁止しておらず、案内ページには掲載しています。
既存サイト側の修正は、このリポジトリの公開作業に含めていません。

## 公開後の確認

- 直下のトップとrobots.txtがHTTP 200で取得できる。
- robots.txtがHTMLではなくプレーンテキストで、禁止ルールがない。
- 6つのサイトマップが正常に取得できる。
- 既存各サイトのURL・canonical・代表ページ・画像が変わっていない。
- 各サイトのPages公開元・カスタムドメイン・更新手順が維持されている。

Search Consoleの既存プロパティや所有権確認設定を作り直す必要はありません。
取得エラーが続く場合は、送信した正確なHTTPS URL、最終読み込み日時、エラー詳細を確認してください。
今回のrobots.txt設置はサイトマップの案内を整備するもので、Googleによる取得・インデックス登録・順位を保証するものではありません。

## 参考資料

- [GitHub Pagesのクイックスタート](https://docs.github.com/en/pages/quickstart)
- [公開元の設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Googleのrobots.txt仕様](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec)
- [Googleのサイトマップ作成・送信](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
