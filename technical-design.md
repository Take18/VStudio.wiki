# 用いるフレームワーク・ライブラリ

## Web

- Next.js(App Router)
- Auth.js
- StoryBook
- tailwindcss
- グローバル状態管理は必要なさそう？

## コメントのpost

- FastAPI
- gensim(Doc2Vec)
- mecab
- numpy
- pandas(開発時)

## バッチ

- gensim(Doc2Vec)
- mecab
- numpy
- pandas(開発時)

# シーケンス

## コメントのpost
```mermaid
sequenceDiagram
    actor User as ユーザー
    participant Next as Next.js
    participant FastAPI
    participant Mongo as MongoDB

    User->>Next: コメントを入力
    Next->>FastAPI: コメントフィルタリングのリクエスト
    FastAPI->>Next: フィルタリング結果（真偽値）
    alt フィルタリング結果が真なら
        Next->>Mongo: コメントを保存
    end
```

# 各アルゴリズム

## コメントのフィルタリング方法
フィルタリングのフローを示す。なお、予めdoc2vecのモデルは作成しておく。
```mermaid
flowchart TD

step0(典型的なコメント例をいくつか配列で持っておく)
-->
step1[/コメント例それぞれに対して\]
-->
step2(mecabを用いてコメント例を形態素レベルに分割する)
-->
step3(doc2vecを用いてコメント例のベクトルを生成する)
-->
step4[\ループ終了/]
-->
step5(入力からフィルタリングしたいコメントを受け取る)
-->
step6(mecabを用いて入力コメントを形態素レベルに分割する)
-->
step7(doc2vecを用いて入力コメントのベクトルを生成する)
-->
step8[/ベクトル化したコメント例それぞれに対して\]
-->
step9(コメント例のベクトルと入力コメントのベクトルのコサイン類似度を計算する)
-->
step10(コサイン類似度が閾値を超えたら真を返す)
-->
step11[\ループ終了/]
-->
step12(偽を返す)
```

## 検索仕様
キーワードによる検索のみ可。空白区切りにより複数キーワード指定可能。キーワード全てが含まれるリソース（vtuber, songs, movies）を検索結果のパネルに表示する。「キーワードが含まれる」の判定は以下の通り。

- vtubers
  - name, channel_url, profileのいずれかに部分一致する
  - tagsのいずれかに完全一致する
- songs
  - name, url, desscription, author\.name, author.channel_urlのいずれかに部分一致する
  - tagsのいずれかに完全一致する
- movies
  - 検索にマッチしたvtubersのいずれかのidがvtuber_idに一致する
  - 検索にマッチしたsongsのいずれかのidがsong_idに一致する
  - url, descriptionのいずれかに部分一致する
  - commentsのいずれかのcontentに部分一致する
  - tagsのいずれかに完全一致する

# API仕様

```yaml
openapi: 3.0.0
info:
  title: VStudio APIs
  version: 1.0
paths:
  /comments:
    post:
      summary: Return if a comment passes the filter.
      requestBody:
        content:
          application/json:
            schema:
              type: object
              required:
                - comment
              properties:
                comment:
                  type: string
      responses:
        200:
          content:
            description: Success.
            application/json:
              schema:
                type: object
                required:
                  - result
                properties:
                  result:
                    type: boolean
        401:
          content:
            description: Unauthorized.
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: "Unauthenticated."
```