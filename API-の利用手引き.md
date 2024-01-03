# 関数一覧
定義場所: `/src/app/utils/article.ts`

## 通信系
* `getArticles()` => `Article[]`
APIから記事の全てを取得する関数

* `getArticle(id: string)` => `Article`
APIから記事を取得する関数（`id`は全記事取得の関数で得た`Article`の`_id`を指定する）

* `postArticle(article: Article)` 
APIに記事を追加する関数（引数の`Article`には`_id`と`_v`はいらない）

* `putArticle(id: string, article: Article)` 
APIの記事を更新する関数（引数の`Article`には`_id`と`_v`はいらない）

* `deleteArticle(id: string)`
APIから記事を削除する関数（`id`は全記事取得の関数で得た`Article`の`_id`を指定する）

## 便利系
* `getSubCategories(articles: Article[])` => `Record<string,string[]>`
記事の`mainCategory`別`subCategory`一覧を取得する関数（返り値は `{ fresher: string[], ... }`）