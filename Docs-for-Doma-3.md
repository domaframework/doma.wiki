## 目的

Doma 3のリリースに向けてドキュメントを英語化する

## 目標

- Java 11がリリースされる2018/9までに完了させる
  - ただし、英語化が完全に完了しなくてもDoma 3は2018年中にリリース予定 

## 方針

- 前に進むことを優先する
  - 完璧な英語は目指さない
    - なんとなく伝わればいい
    - 後からブラッシュアップすればいい
    - 元のドキュメントには冗長な記載もあるので必要なところだけを英語にする
  - 用語の一貫性はあんまり気にしない
    - 後で統一する
- [Google Developer Documentation Style Guide](https://developers.google.com/style/)を参考にする

## 対象ドキュメント

`doma-3`ブランチの下記のディレクトリ以下のファイル  
https://github.com/domaframework/doma/tree/doma-3/docs/sources

## 進め方

- 担当分担表に名前を記載してから開始
- `doma-3`ブランチにPRを送る
- [gitter](https://gitter.im/domaframework/doma) で意見交換する

## 担当分担表

|ファイル名|担当者|ステータス|コメント（何でもOK）|
|---|---|---|---|
|query/batch-delete.rst|  |   |   |
|query/batch-insert.rst   |   |   |   |
|query/batch-update.rst   |   |   |   |
|query/delete.rst|   |   |   |
|query/factory.rst|   |   |   |
|query/function.rst|   |   |   |
|query/index.rst|   |   |   |
|query/insert.rst|   |   |   |
|query/procedure.rst|   |   |   |
|query/script.rst|   |   |   |
|query/select.rst|   |   |   |
|query/sql-processor.rst|   |   |   |
|query/update.rst|   |   |   |
|query-builder/index.rst|   |   |   |
|annotation-processing.rst|   |   |   |
|basic.rst|   |   |   |
|build.rst|   |   |   |
|changelog.rst|   |   |   |
|config.rst|   |   |   |
|dao.rst| backpaper0 |   |   |
|development.rst|   |   |   |
|domain.rst| nakamura-to |   |   |
|embeddable.rst|   |   |   |
|entity.rst| nakamura-to | 済 |   |
|expression.rst|   |   |   |
|faq.rst|   |   |   |
|getting-started-eclipse.rst|   |   |   |
|getting-started-idea.rst|   |   |   |
|index.rst|nakamura-to| 済 |   |
|integration-test.rst|   |   |   |
|kotlin-support.rst|   |   |   |
|lombok-support.rst|   |   |   |
|release-notes.rst|   |   |   |
|sql.rst|   |   |   |
|transaction.rst|   |   |   |