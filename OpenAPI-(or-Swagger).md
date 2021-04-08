# OpenAPI のモックサーバ・テスト

以下、Spec というのは OpenAPI Spec ファイルのこと。

- Prism (Node.js): Spec に従ってレスポンスをランダム生成してくれる。自前の実装と結合することはできない？Docker イメージあり。
- Dredd (?): スペックにしたがってサーバへリクエストを送り、返答をテストしてくれる。
- connexion (Python): Spec に従ってモックサーバを動かしてくれる。実装と結合でき、未実装の部分はスペックの example セクションで指定されたものが返る。
  - 内部的には Flask, tornado, asyncio などの上で動いている。
  - Swagger Codegen で `-l python-flask` とするとこれが使われる。
- FastAPI (Python): connexion とは逆のアプローチで、Python の型ヒントから OpenAPI の I/F を実装してくれる。スペックなども自動生成。
  - https://fastapi.tiangolo.com/ja/

## 参考文献

- https://future-architect.github.io/articles/20191008/
- Welcome to Connexion’s documentation!: https://connexion.readthedocs.io/en/latest/index.html
- Connexion Example REST Service: https://github.com/hjacobs/connexion-example
- Connexion Example REST Service with Redis Store: https://github.com/hjacobs/connexion-example-redis-kubernetes