## 概要

### アプリケーションエンジニア

1. 初めてのテスト
1. 初めてのCLI
    - 処理を構造体に移行
    - バリデーション
    - インターフェイス
1. ファイルIO
1. JSON
    - ブラウザのdeveloper tools でのJSONの操作
    - GoでのJSONの取り扱い
    - 複雑な構造のJSON
1. testify
1. 初めてのHTTPサーバー
    - Hello, world!
    - HTTPの基本
        - メソッド
        - URL
            - パス
            - クエリパラメータ
        - ヘッダー
        - ボディ
1. データベース
    - Docker
    - 素のSQL
    - ORM(gorm)
    - DBマイグレーション(goose)
1. パッケージ
    - ディレクトリ配置
    - ファイル配置
    - パッケージの分け方
        - データの種類で分ける方法
        - データのドメインに基づいて分ける方法
        - 依存関係に基づいて分ける方法
1. goa
    - OpenAPI
    - designを書いてみる
1. データ構造とモデリング
    - 一般的によく使われるデータ構造
        - 構造体
        - 配列型（スライス）
        - 集合型（順序なし）
        - 列挙型
        - 連想配列型
        - 参照（FK）
    - どのように型を分けるべきか
        - 共通の属性で分ける？
        - 共通のメソッドで分ける？
        - ライフサイクル？
1. JSONの詳しい使い方
    - 構造が不定のデータの扱い
    - [データ互換性](https://zenn.dev/hsaki/articles/go-convert-json-struct)
1. Google App Engineで動かす
    - デプロイ
    - デバッグ
    - バージョニング

### アーキテクト

- ビルド
    - Makefile
    - その他？
1. 非同期処理
    - [Cloud Tasks vs Cloud Pub/Sub](https://cloud.google.com/tasks/docs/comp-pub-sub?hl=ja)
    - [Cloud Tasks + AppEngine](https://cloud.google.com/tasks/docs/creating-appengine-tasks?hl=ja)
- 環境構築
    - 環境の違いを統合
        - 本番環境
        - ステージング環境
        - ローカル環境
        - テスト環境
        - CI環境(GitHub Actions等)
    - Docker Compose
    - 環境変数の使い方
- 本番環境
    - アプリケーションサーバー
        - Google App Engine
        - Google Cloud Run
    - データベース
        - Cloud SQL
            - MySQL
            - PostgreSQL
        - Datastore
    - 非同期処理
        - Cloud Tasks(App Engineと一緒に使う)
        - Cloud Pub/Sub
        - Cloud Functions
