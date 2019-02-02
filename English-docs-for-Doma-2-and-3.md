## 目的

Doma 2のドキュメントを英語化する（Doma 2から派生するDoma 3のドキュメントも英語化する）

## 目標

- Doma 3がリリースされる頃には全部英語化されていることを目指す
  - Doma 3はRaw String LiteralsがJavaに導入されたらリリースする予定です

## 方針

- とにかく前に進むことを優先する
  - 完璧な英語は目指さない
    - なんとなく伝わればいい
    - 後からブラッシュアップすればいい
  - 元のドキュメントには冗長な記載もあるので必要なところだけを英語にする
  - 用語の一貫性はあんまり気にしない
    - 後で徐々に統一すればいい
- [Google Developer Documentation Style Guide](https://developers.google.com/style/)を参考にする
- [Room Persistence Library](https://developer.android.com/training/data-storage/room/index.html)も参考にする
  - Googleが作ったDBアクセスのライブラリなので参考にできる表現がそれなりにあるのでは？

## 対象ドキュメント

`master`ブランチの下記のディレクトリ以下のファイル  
https://github.com/domaframework/doma/tree/master/docs/

## 進め方

- 担当分担表に名前を記載してから開始
  - 複数ドキュメントにまたがる修正もあるので、その辺りは臨機応変に。多少のコンフリクトは許容していきます
- `master`ブランチにPRを送る
- [gitter](https://gitter.im/domaframework/doma) で意見交換する

## 担当分担表

|ファイル名|主担当者|ステータス|コメント（何でもOK）|
|---|---|---|---|
|query/batch-delete.rst| glory_of | PR | [PR出しました](https://github.com/domaframework/doma/pull/293)  |
|query/batch-insert.rst   | glory_of | 済  | [PR出しました](https://github.com/domaframework/doma/pull/292)  |
|query/batch-update.rst   | glory_of | 済  | [PR出しました](https://github.com/domaframework/doma/pull/249)  |
|query/delete.rst| glory_of | 済 | [PR出しました　](https://github.com/domaframework/doma/pull/235)  |
|query/factory.rst|  nakamura-to | 済  |   |
|query/function.rst| nakamura-to  | 済  |   |
|query/index.rst| nakamura-to  | 済  |   |
|query/insert.rst| glory_of  | 済 | [PR出しました](https://github.com/domaframework/doma/pull/229)  |
|query/procedure.rst| nakamura-to  | 済  |   |
|query/script.rst| nakamura-to  | 済  |   |
|query/select.rst| glory_of | 済 | [PR出しました](https://github.com/domaframework/doma/pull/244)  |
|query/sql-processor.rst| nakamura-to  | 済  |   |
|query/update.rst| glory_of | 済 | [PR出しました](https://github.com/domaframework/doma/pull/232)  |
|query-builder/index.rst| nakamura-to  | 済  |   |
|annotation-processing.rst| nakamura-to  | 済  |   |
|basic.rst| nakamura-to | 済  |   |
|build.rst| nakamura-to  | 済  |   |
|changelog.rst| nakamura-to | 済  | 削除しました  |
|config.rst| nakamura-to |  済 |   |
|dao.rst| backpaper0 | 済 |   |
|development.rst| nakamura-to  | 済 |   |
|domain.rst| nakamura-to | 済  |   |
|embeddable.rst| nakamura-to  | 済  |   |
|entity.rst| nakamura-to | 済 |   |
|expression.rst| bufferings | 済 |   |
|faq.rst| nakamura-to  | 済  |   |
|getting-started-eclipse.rst| glory_of | 済  | [PR出しました](https://github.com/domaframework/doma/pull/250)  |
|getting-started-idea.rst| glory_of  | 済 | [PR出しました](https://github.com/domaframework/doma/pull/274)  |
|index.rst|nakamura-to| 済 |   |
|integration-test.rst| nakamura-to  |  済 |  削除しました |
|kotlin-support.rst| nakamura-to  | 済  |   |
|lombok-support.rst| nakamura-to  | 済  |   |
|release-notes.rst| nakamura-to  | 済  |   |
|sql.rst| nakamura-to  | 済  |   |
|transaction.rst| bufferings | 済 |   |

## Tips & FAQ
### ドキュメントはどんな形式？
reStructuredTextという形式で記述しています。  
http://www.sphinx-doc.org/ja/stable/rest.html

### ドキュメントをビルドするには何が必要？
pythonとpipです。
必要なライブラリはdocsディレクトリで次のようにしてインストールできます。
```sh
$ cd docs
$ pip install -r requirements.txt
```
稼動確認がとれているのはpython 3.7.1です。
macOSで確認していますが、Windowsでも大丈夫なはず？

### ドキュメントをビルドしてローカルで確認するには？
docsディレクトリで`sphinx-autobuild . _build/html`を実行します。
```sh
$ cd docs
$ sphinx-autobuild . _build/html
```
ブラウザで`http://127.0.0.1:8000`にアクセスするとビルドされたドキュメントを確認できます。

ドキュメントへの修正は即座にブラウザ上に反映されます。

### ビルドの環境が用意できない...
ビルドが通るかどうかの確認は省略してPRを送ってもらって大丈夫です。
ビルドの確認は別の人（nakamura-to）がやります。

### ビルドされたドキュメントを他の人にも見てもらいたい
`master` ブランチにマージされると下記のサイトに反映されます。  
https://doma.readthedocs.io/en/latest/