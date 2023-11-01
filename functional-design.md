# 画面設計
## 画面一覧

画面名|説明
--|--
トップ画面（総合タブ）|動画・楽曲・VTuberのパネルが並んで表示される
トップ画面（楽曲タブ）|楽曲パネルのみが表示される
トップ画面（VTuberタブ）|VTuberパネルのみが表示される
トップ画面（動画タブ）|動画パネルのみが表示される
楽曲詳細画面|楽曲情報と歌っているVTuber一覧を表示
VTuber詳細画面|所属等情報と出している歌動画一覧
動画詳細画面|高評価数・感想コメント・プレイヤー表示・（コメント入力｜認証ボタン）
## 画面遷移図
```mermaid
flowchart TD
subgraph TOP[トップ画面]
    all(トップ（総合タブ）)
    songs(トップ（楽曲タブ）)
    vtubers(トップ（VTuberタブ）)
    movies(トップ（動画タブ）)
end

song(楽曲詳細)
vtuber(VTuber詳細)
movie(動画詳細)

all<-->|パネル切替|songs
all<-->|パネル切替|vtubers
all<-->|パネル切替|movies
songs<-->|パネル切替|vtubers
vtubers<-->|パネル切替|movies
movies<-->|パネル切替|songs
all-->|検索|all
songs-->|検索|songs
vtubers-->|検索|vtubers
movies-->|検索|movies

all-->song
all-->vtuber
all-->movie
songs-->song
vtubers-->vtuber
movies-->movie
song<-->movie
vtuber<-->movie
song-->vtuber
movie-->|認証|movie
```

## 画面レイアウト
![画面レイアウト](VStudio.drawio.svg)

## 表示内容・画面アクション
画面名・パーツ名|項目名|アクション説明
--|--|--
ヘッダー（共通）|ロゴ|クリックでトップ画面（総合タブ）へ遷移
||フィルタボタン|クリックでソート・詳細検索オープン。ソートは総合タブ以外で使用可能。
||検索ボックス|入力したワードで検索されトップ画面に遷移。トップ画面からは今開いているタブ、各詳細画面からは総合タブに。
トップ画面（総合タブ）|タブ選択ボタン|クリックで各タブへ遷移
||パネル一覧|歌ってみたパネル・楽曲パネル・VTuberパネルを縦並びに表示。最下までスクロールすると自動ロードする（無限スクロール）
||歌ってみたパネル>プレイヤー|YouTube埋め込み。クリックで動画再生
||歌ってみたパネル>プレイヤー以外|クリックで歌ってみた詳細画面へ遷移
||歌ってみたパネル>再生数|動画の再生数を表示
||歌ってみたパネル>高評価数|動画の高評価数を表示
||歌ってみたパネル>コメント|評価数の多いコメント1件を表示
||歌ってみたパネル>タグ|この歌ってみた動画につけられたタグ数件（横並びで表示できる量）を表示
||楽曲パネル>プレイヤー|YouTube埋め込み。クリックで原曲再生。原曲がYouTubeになければ代替画像
||楽曲パネル>プレイヤー以外|クリックで楽曲詳細画面へ遷移
||楽曲パネル>VTuber名|この楽曲を歌っているVTuberの名前を再生数順で上から数名表示
||楽曲パネル>タグ|この楽曲につけられたタグ数件（横並びで表示できる量）を表示
||VTuberパネル>登録者数|そのチャンネルの登録者数を表示
||VTuberパネル>歌ってみたタイトル|このVTuberが投稿している歌ってみたの楽曲タイトルを再生数順で上から数件表示
||VTTuberパネル>タグ|このVTuberにつけられたタグ数件（横並びで表示できる量）を表示
楽曲詳細画面|原曲プレイヤー|YouTube埋め込み。原曲を再生。
||原曲チャンネル・アイコン|クリックでYouTubeのチャンネルページへ遷移
||タグ|クリックするとそのタグで検索された結果の画面へ遷移
||歌ってみた一覧|この曲の歌ってみた動画情報を縦並びに表示。最下までスクロールすると自動ロードする。
||歌ってみた動画プレイヤー|YouTube埋め込み。クリックで再生。
VTuber詳細画面|VTuber名・アイコン|クリックでYouTubeのチャンネルページへ遷移
||タグ|クリックするとそのタグで検索された結果の画面へ遷移
||歌ってみた一覧|このVTuberが投稿している歌ってみた動画情報を縦並びに表示。最下までスクロールすると自動ロードする。
||歌ってみた動画プレイヤー|YouTube埋め込み。クリックで再生。
歌ってみた詳細画面|プレイヤー|YouTube埋め込み。クリックで再生。
||VTuber名・アイコン|クリックでYouTubeのチャンネルページへ遷移
||タグ|クリックするとそのタグで検索された結果の画面へ遷移


# バッチ設計
## バッチ処理一覧
- 歌ってみた動画取得
- コメント取得
- 原曲動画取得

## バッチ処理フロー
### 歌ってみた動画取得フロー
```mermaid
flowchart TD
batchStart(バッチ処理開始)
-->
step0[チャンネルのリストをあらかじめ持っておく]
-->
step1[/各チャンネルに対して\]
-->
step2[YouTubeAPIへそのチャンネルの動画一覧取得リクエスト]
-->
step3[/取得した各動画に対して\]
-->
step4[歌ってみた動画である？]
-->
|Yes|step5[既に持っているデータでない？]
-->
|Yes|step6[動画情報をMongoDBへ保存]
-->
step7[原曲タイトルをMongoDBへ保存]
-->
step8[\各動画に対するループ終了/]
-->
step9[\各チャンネルに対するループ終了/]
-->
batchEnd(バッチ処理終了)

step4-->|No|step3
step5-->|No|step3
```

### コメント取得処理フロー
```mermaid
flowchart TD
batchStart(バッチ処理開始)
-->
step1[/DBに持っている各動画に対して\]
-->
step2[コメントをDBに持っている？]
-->
|No|step3["投稿から3ヶ月以内or(6n+3)ヶ月？"]
-->
|Yes|step4[YouTubeAPIにコメント取得のリクエスト]
-->
step5[コメントのフィルタリング]
-->
step6[フィルタリングされたコメントをMongoDBへ保存]
-->
step7[\ループ終了/]
-->
batchEnd(バッチ処理終了)

step2-->|Yes|step1
step3-->|No|step1
```

### 原曲動画取得
```mermaid
flowchart TD
batchStart(バッチ処理開始)
-->
step1[/DBに持っている各原曲タイトルに対して\]
-->
step2[YouTubeAPIに動画情報取得リクエスト]
-->
step3[その動画情報をDBに持っている？]
-->
|No|step4[原曲情報をMongoDBに保存]
-->
step5[再生数・高評価数をMongoDBに保存]
-->
step6[\ループ終了/]
-->
batchEnd(バッチ処理終了)

step3-->|Yes|step5
```

# DB設計
## RDBっぽく正規化
```mermaid
erDiagram
  vtubers {
    int id PK
    string name "VTuber名"
    string icon_path "チャンネルアイコンのパス"
    int subscribers "チャンネル登録者数"
    string channel_url "チャンネルのURL"
    text profile "プロフィール"
  }

  songs {
    int id PK
    string name "楽曲名"
    int author_id FK
    int plays "再生数"
    int goods "高評価数"
    string videoId "ビデオID"
    text description "概要"
    date uploaded_at "投稿日"
  }

  movies {
    int id PK
    int vutber_id FK
    int song_id FK
    int plays "再生数"
    int goods "高評価数"
    string videoId "ビデオID"
    text description "概要"
    date uploaded_at "投稿日"
  }

  comments {
    int id PK
    int movie_id FK
    text content "コメント内容"
    int goods "高評価数"
  }

  authors {
    int id PK
    string name "チャンネル名"
    string icon_path "チャンネルアイコンのパス"
    string channel_url "チャンネルのURL"
  }

  tags {
    string name PK "タグ名"
  }

  vtuber_tags {
    string tag_name FK
    int vtuber_id FK
  }

  song_tags {
    string tag_name FK
    int song_id FK
  }

  movie_tags {
    string tag_name FK
    int movie_id FK
  }

  author_tags {
    string tag_name FK
    int author_id FK
  }

  authors ||--o{ songs: ""
  songs ||--o{ movies: ""
  vtubers ||--o{ movies: ""
  movies ||--o{ comments: ""
  vtubers ||--o{ vtuber_tags: ""
  tags ||--o{ vtuber_tags: ""
  songs ||--o{ song_tags: ""
  tags ||--o{ song_tags: ""
  movies ||--o{ movie_tags: ""
  tags ||--o{ movie_tags: ""
  authors ||--o{ author_tags: ""
  tags ||--o{ author_tags: ""
```

## 非正規化
- vtubersコレクション
```json
{
    "description": "VTuberコレクション",
    "bsonType": "object",
    "properties": {
        "name": {
            "bsonType": "string"
        },
        "icon_path": {
            "bsonType": "string"
        },
        "subscribers": {
            "bsonType": "int"
        },
        "channel_url": {
            "bsonType": "string"
        },
        "profile": {
            "bsonType": "string"
        },
        "tags": {
            "bsonType": "array",
            "items": {
                "bsonType": "string"
            }
        }
    }
}
```

- songsコレクション
```json
{
    "description": "楽曲コレクション",
    "bsonType": "object",
    "properties": {
        "name": {
            "bsonType": "string"
        },
        "plays": {
            "bsonType": "number"
        },
        "goods": {
            "bsonType": "number"
        },
        "videoId": {
            "bsonType": "string"
        },
        "description": {
            "bsonType": "string"
        },
        "uploaded_at": {
            "bsonType": "date"
        },
        "author": {
            "bsonType": "object",
            "properties": {
                "name": {
                    "bsonType": "string"
                },
                "icon_path": {
                    "bsonType": "string"
                },
                "channel_url": {
                    "bsonType": "string"
                }
            }
        },
        "tags": {
            "bsonType": "array",
            "items": {
                "bsonType": "string"
            }
        }
    }
}
```

- moviesコレクション
```json
{
    "description": "歌ってみたコレクション",
    "bsonType": "object",
    "properties": {
        "vtuber_id": {
            "bsonType": "objectId",
            "description": "歌っているVTuber"
        },
        "song_id": {
            "bsonType": "objectId",
            "description": "歌っている楽曲"
        },
        "plays": {
            "bsonType": "number"
        },
        "goods": {
            "bsonType": "number"
        },
        "videoId": {
            "bsonType": "string"
        },
        "description": {
            "bsonType": "string"
        },
        "uploaded_at": {
            "bsonType": "date"
        },
        "comments": {
            "bsonType": "array",
            "items": {
                "bsonType": "object",
                "properties": {
                    "content": {
                        "bsonType": "string"
                    },
                    "goods": {
                        "bsonType": "number"
                    }
                }
            }
        },
        "tags": {
            "bsonType": "array",
            "items": {
                "bsonType": "string"
            }
        }
    }
}
```