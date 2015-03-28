このページでは、Domaのライブラリを1つ下位のバージョンから上位のバージョンへ変国する際の注意点のみを記します。

すべての変更点を知りたい場合は[リリースノート](http://doma.readthedocs.org/ja/stable/release-notes/)を参照してください。

## 2.2.0

2.1.0 からバージョンアップをするには以下の点に注意してください。

### ネーミング規約の変更

[NamingType](http://static.javadoc.io/org.seasar.doma/doma/2.2.0/org/seasar/doma/jdbc/entity/NamingType.html)
 の次の列挙子の振る舞いが変更されています。

- SNAKE_LOWER_CASE
- SNAKE_UPPER_CASE

2.1.0 と同等の振る舞いを期待する場合は、代わりに次の列挙子を使ってください。

- LENIENT_SNAKE_LOWER_CASE
- LENIENT_SNAKE_UPPER_CASE

または、 `@Table` や `@Column` で名前を明示してください。 

### EntityType のいくつかのメソッドの仕様を変更

__アプリケーションから直接呼び出していない限り、この変更点の影響を受けることはありません。__

[EntityType](http://static.javadoc.io/org.seasar.doma/doma/2.2.0/org/seasar/doma/jdbc/entity/EntityType.html)
 のいくつかのメソッドが、ネーミング規約適用前の値を返すようになりました。

- getTableName
- getQualifiedTableName

ネーミング規約適用後の値を取得するには、2.2.0で導入された同名のメソッドを使ってください。

### EntityPropertyType のいくつかのメソッドの仕様を変更

__アプリケーションから直接呼び出していない限り、この変更点の影響を受けることはありません。__

[EntityPropertyType](http://static.javadoc.io/org.seasar.doma/doma/2.2.0/org/seasar/doma/jdbc/entity/EntityPropertyType.html)
 のいくつかのメソッドが、ネーミング規約適用前の値を返すようになりました。

- getColumnName

ネーミング規約適用後の値を取得するには、2.2.0で導入された同名のメソッドを使ってください。

### Mssql2008Dialect に特化したSQLファイルの命名形式の変更

[Mssql2008Dialect](http://static.javadoc.io/org.seasar.doma/doma/2.2.0/org/seasar/doma/jdbc/dialect/Mssql2008Dialect.html) に特化したSQLファイルの名前は、拡張子 `sql` の前に `-mssql` を付与してください。
例えば、`selectById-mssql.sql` のようにしてください。
