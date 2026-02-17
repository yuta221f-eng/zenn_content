---
title: "PythonとYouTube Data API v3で構築する「動画投稿完全自動化ボット」開発ログ"
emoji: "🚀"
type: "tech"
topics: ['tech', 'python', 'automation', 'ai']
published: true
---

YouTubeチャンネルの運用において、最も高いハードルは「継続」です。動画の企画、編集、そして日々のアップロード作業。これらをすべて手動で行うのは、エンジニアリングの力で解決すべき「非効率なタスク」と言えます。
本記事では、Pythonを用いてYouTube Data API v3を叩き、動画のアップロードからメタデータの設定までを自動化するボットの開発プロセスを共有します。
---
## 1. 解決したい課題とシステム構成
### 課題 (Issue)
*   動画投稿時のタグ付け、説明文入力が手動で面倒。
*   決まった時間に投稿するための待機時間が無駄。
*   複数チャンネルを運用する場合、ログイン・ログアウトの切り替えが苦痛。
### 解決策 (Solution)
Pythonスクリプトによる**一括自動投稿システム**の構築。
Google Cloud Consoleで発行したOAuth 2.0クライアントIDを利用し、セキュアにAPIを操作します。
---
## 2. 開発環境の準備
まず、必要なライブラリをインストールします。
```bash
pip install --upgrade google-api-python-client google-auth-httplib2 google-auth-oauthlib
```
Google Cloud Consoleにて「YouTube Data API v3」を有効化し、`client_secrets.json`をダウンロードしてプロジェクトルートに配置してください。
---
## 3. 実装：動画アップロードボット
以下は、指定した動画ファイルとメタデータをYouTubeにアップロードするコアスクリプトです。
```python
import os
import google.oauth2.credentials
import google_auth_oauthlib.flow
from googleapiclient.discovery import build
from googleapiclient.errors import HttpError
from googleapiclient.http import MediaFileUpload
SCOPES = ['https://www.googleapis.com/auth/youtube.upload']
API_SERVICE_NAME = 'youtube'
API_VERSION = 'v3'
def get_authenticated_service():
    flow = google_auth_oauthlib.flow.InstalledAppFlow.from_client_secrets_file(
        'client_secrets.json', SCOPES)
    credentials = flow.run_local_server(port=0)
    return build(API_SERVICE_NAME, API_VERSION, credentials=credentials)
def initialize_upload(youtube, options):
    body = {
        'snippet': {
            'title': options['title'],
            'description': options['description'],
            'tags': options['tags'],
            'categoryId': options['category_id']
        },
        'status': {
            'privacyStatus': options['privacy_status'], # 'public', 'private', 'unlisted'
            'selfDeclaredMadeForKids': False,
        }
    }
    insert_request = youtube.videos().insert(
        part=','.join(body.keys()),
        body=body,
        media_body=MediaFileUpload(options['file'], chunksize=-1, resumable=True)
    )
    resumable_upload(insert_request)
def resumable_upload(request):
    response = None
    error = None
    retry = 0
    max_retries = 10
    while response is None:
        try:
            print("Uploading file...")
            status, response = request.next_chunk()
            if response is not None:
                if 'id' in response:
                    print(f"✅ Video id '{response['id']}' was successfully uploaded.")
                else:
                    exit(f"❌ The upload failed with an unexpected response: {response}")
        except HttpError as e:
            if e.resp.status in [500, 502, 503, 504]:
                error = f"A retriable HTTP error {e.resp.status} occurred"
            else:
                raise
        except Exception as e:
            error = f"A retriable error occurred: {e}"
        if error:
            print(error)
            retry += 1
            if retry > max_retries:
                exit("Reached max retries.")
if __name__ == '__main__':
    youtube = get_authenticated_service()
    video_options = {
        'file': 'path/to/your/video.mp4',
        'title': 'Pythonで自動化する最強のボット',
        'description': 'この動画はPythonスクリプトによって自動アップロードされました。',
        'tags': ['Python', 'Automation', 'YouTube API'],
        'category_id': '28', # 28はScience & Technology
        'privacy_status': 'private' # テスト時はprivate推奨
    }
    initialize_upload(youtube, video_options)
```
### ✅ 実装のポイントと注意点（Tips）
*   **Quota（割当）の罠**: YouTube Data APIには1日あたりの割当（デフォルト10,000ユニット）があります。動画のアップロードは1回につき約1,600ユニットを消費するため、無制限に投稿できるわけではありません。大規模運用の場合は割当増加の申請が必要です。
*   **チャンクアップロード**: `resumable=True`に設定することで、ネットワークが不安定な場合でも中断した箇所からアップロードを再開できます。
*   **カテゴリID**: `categoryId`は数値で指定します。YouTube APIの`videoCategories().list`メソッドで最新のリストを確認することをお勧めします。
---
## 4. まとめと今後の展望
今回は動画投稿の「自動化」に焦点を当てましたが、これをベースに「トレンドワードを抽出してAIに台本を書かせる」「ffmpegで動画を自動生成する」といった機能を組み合わせることで、完全自律型のチャンネル運用が可能になります。
このボットが実際に稼働し、動画が生成・投稿される様子はYouTubeチャンネルでも公開しています。コードのさらに詳細な解説や、エラーハンドリングの応用編に興味がある方は、ぜひ以下のリンクから動画をチェックしてみてください。
[実際の動作デモはこちら（YouTubeチャンネルへ）]
---
### 💡 X（Twitter）投稿用要約
Zenn記事公開と同時に、以下の内容をXでポストします。
