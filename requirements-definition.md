# ペルソナ

24歳男性。フリーランスエンジニア。
最近の趣味はVTuberの配信を見ること。特に、以前は配信といえばスマホでYouTubeを開いてゲーム実況や雑談配信ばかり見ていたが、オンライン上で行われる、自宅のPCで見られるようなライブや現地でのライブにも足を運ぶようになり、VTuberというものを配信者という捉え方からクリエイター・アーティストという捉え方をするようになってきた。

歌やライブを聴いているときは、どんな気持ちをどう表現しているのか、そんなことを考えてしまう。オリジナル曲を聴く時には、歌詞や歌い方を通じてその人のことを知りたい、そんな気持ちになる。

# 要求（箇条書き）

- あるVTuberがどんな歌を歌っているのか一目で知りたい（YouTubeを見ても動画一覧か再生リストを見るしかなく、人によっては非常に探しにくい）。
- ある曲を歌っているVTuberは誰がいるのか知りたい。聴き比べたい。
    - 検索すれば出てくるけど、関連順や再生数順でヒットする。どんな表現の仕方なのかで検索をかけたい
- あるVTuberがたくさん歌ってみたを出しているけど、ボカロの曲だけを知りたい。あるボカロPさんの曲だけを知りたい。
- 自分以外の人が歌を聴いてどんな思いを感じたのか知りたい（YouTubeのコメントからそういう内容を拾ってほしい）。

# 要求（整理）

- VTuberの名前からそのVTuberが歌っている歌の検索ができる
- 歌のタイトルからその歌を歌っているVTuberの検索ができる
- ジャンルや作詞者・作曲者などのタグを検索条件にできる
- それぞれの歌へのコメントから、歌い方や心情に関するものを抽出して表示できる
- コメントの内容で検索ができる
- そのVTuberがどのような感情を表現しているのかコメントをつけられる

# 機能要件
## 画面

- トップ画面（検索・表示）
  - 動画のパネル・楽曲のパネル・VTuberのパネルが縦に並んで表示される。
  - 「動画」タブ・「楽曲」タブ・「VTuber」タブがある。押すとそれぞれのみのパネル表示となる。
  - デフォルトはアクセスの多い順。
  - 動画のパネルにはプレイヤー・代表的なコメント・再生数・高評価数がある。
  - 検索ボックスがある。タイトル・作曲者・コメントなどでマルチ検索。
  - （未認証の場合）認証ボタン
- 楽曲詳細画面
  - 作詞者・作曲者
  - 歌っているVTuber一覧
- VTuber詳細画面
  - 所属・チャンネル登録者数
  - 出している歌ってみた一覧
- 歌ってみた動画詳細画面
  - 感想コメント
  - プレイヤー表示
  - コメント入力（認証済みのみ）

## 認証
- Googleアカウント
- Facebookアカウント？
- Xアカウント？

## バッチ処理

- YouTubeAPIを用いた楽曲収集
- YouTubeAPIを用いたコメント収集
- 収集したコメントのフィルタリング

# アーキテクチャ
```mermaid
flowchart LR

subgraph VERCEL[Vercel]
    next(Next.js)
end

subgraph AWS[AWS]
    batch(Lambda\nPython)
    fastAPI(Lambda, API Gateway\nFastAPI)
end

subgraph ATLAS[atlas]
    mongo[(MongoDB)]
end

subgraph YOUTUBE[YouTube]
    youtube(YouTubeAPI)
end

%% relations
next<-->mongo
next<-->fastAPI
batch-->mongo
batch<-->youtube
```

# 処理フロー
## バッチ処理
```mermaid
flowchart TD
batchStart(バッチ処理開始)
-->
step1[PythonでYouTubeAPIへ動画取得のリクエスト]
-->
step2[動画情報をMongoDBへ保存]
-->
step3[/取得した各動画に対して\]
-->
step4[YouTubeAPIへコメント取得のリクエスト]
-->
step5[コメントのフィルタリング]
-->
step6[フィルタリングしたコメントをMongoDBへ保存]
-->
step7[\ループ終了/]
-->
batchEnd(バッチ処理終了)
```

## 画面フロー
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

TOP-->|検索|TOP
all-->song
all-->vtuber
all-->movie
songs-->song
vtubers-->vtuber
movies-->movie
song<-->movie
vtuber<-->movie
```

### コメント機能
動画詳細画面にてコメントの送信ができるが、Pythonのプログラムへリクエストを送る。適切なコメントかフィルタリングし、問題なければPythonからMongoDBへデータ挿入を行う。

# 非機能要件
*わからん！！*
- レスポンス速度
- バッチ処理実行スパンは1ヶ月

# アプリケーション名
**VStudio**