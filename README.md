# Python & FastAPI 速習ロードマップ

Java 経験者が Python と Web フレームワーク FastAPI を最速で学び、簡単な Web アプリケーションを構築するための学習リポジトリです。

## 🎯 このプロジェクトの目的

バックエンド開発に必要な以下のサイクルを実践的に学びます。

- Python の基本的なデータ構造を理解する。
- FastAPI で API サーバーを構築する。
- GET/POST リクエストを処理する。
- Jinja2 テンプレートエンジンを使い、動的に HTML を生成する。

---

## 🚀 セットアップと実行方法

1.  **リポジトリをクローン**

    ```bash
    git clone <このリポジトリのURL>
    cd <リポジトリ名>
    ```

2.  **仮想環境の作成と有効化**

    ```bash
    # 仮想環境を作成
    python -m venv .venv
    # 仮想環境を有効化 (Windows)
    .venv\Scripts\activate
    # 仮想環境を有効化 (macOS/Linux)
    source .venv/bin/activate
    ```

3.  **依存ライブラリのインストール**

    ```bash
    pip install -r requirements.txt
    ```

4.  **アプリケーションの実行**

    ```bash
    python main.py
    ```

5.  **ブラウザでアクセス**
    Web ブラウザを開き、 `http://127.0.0.1:8000` にアクセスしてください。

---

## 📚 学習ステップの概要

このプロジェクトは、以下のステップで構成されています。詳細はソースコード内のコメントも参照してください。

### Step 1: Python のデータ構造

FastAPI で多用する JSON 形式と親和性の高い、Python の**辞書(dict)**と**リスト(list)**の扱いに慣れます。

### Step 2: FastAPI 入門 & Step 3: API 通信

FastAPI で最もシンプルな API サーバーを起動し、`/api/users` というエンドポイントから JSON データを返す方法を学びました。CORS の設定もここで行います。

### Step 4: テンプレートエンジン

Jinja2 を使い、Python のデータを HTML テンプレートに埋め込んで、サーバーサイドで動的な Web ページを生成する方法を学びました。

### Step 5: 実践プロジェクト（簡易掲示板）

GET（ページ表示）と POST（データ送信）の両方を処理する、インタラクティブな掲示板アプリケーションを構築しました。これにより、Web アプリケーションの基本的なデータフローを完結させています。
