# [ESGForum]()

<div align="center" style="display:flex;">
    <img src="https://github.com/ESGForumWebSiteDev/project_ESGForumWebSiteDev_main-deployment-repo/assets/55650732/248f935f-a82f-44a3-bda5-50a8681b8681" width="100" alt="logo"/>
</div>

# 1. サービス紹介
> 大学ESG実践フォーラムウェブサイト
---
<br>

# 2. チームメンバー紹介
|                                         [キム・ユミン](https://github.com/yuminn-k)                                          |                                         [イ・ジェイル](https://github.com/Jaeil-Lee)                                          |                                         [カン・ジュウォン](https://github.com/Z00One)                                          |                                         [イ・ジュヒョン](https://github.com/d556f8)                                    
| :--------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------: |
| <img src="https://avatars.githubusercontent.com/u/55650732?v=4" width=400px alt="ユミン"/> | <img src="https://avatars.githubusercontent.com/u/108773192?v=4" width=400px alt="ジェイル"> | <img src="https://avatars.githubusercontent.com/u/102473964?v=4" width=400px alt="ジュウォン"/> | <img src="https://avatars.githubusercontent.com/u/64972038?v=4" width=400px alt="ジュヒョン"/> | 
|                       Project Leader                        |                            Frontend                            |                            Full-Stack                            |                          Full-Stack                          
---
<br>

# 3. コア機能
- 会員登録/ログイン機能
  - 管理者が登録許可しなければログインできないように実装
- 投稿機能
  - quillスマートエディタを使用して多数の画像、ファイル添付可能
  - 管理者だけ投稿できるように実装
- 管理者機能
  - 委員会、委員会メンバー管理
  - 一般会員入会手続き

---
<br>

# 4. ERD設計
<img width="1065" alt="erd" src="https://github.com/ESGForumWebSiteDev/project_ESGForumWebSiteDev_main-deployment-repo/assets/55650732/65f62630-1031-40d8-9e2f-895b15c08255">

---
<br>

# 5. プロジェクト構造

---
<br>

# 6. 技術スタック

### フロントエンド
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)

### バックエンド
![Laravel](https://img.shields.io/badge/laravel-%23FF2D20.svg?style=for-the-badge&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white)

### 配布
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
> +AWS EC2
> AWS S3

### コラボレーションツール
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![Visual Studio Code](https://img.shields.io/badge/Visual%20Studio%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Gather](https://img.shields.io/badge/gather-%23007ACC.svg?style=for-the-badge&logo=ros&logoColor=white)
---
<br>

# 7. Git Branch 戦略
```markdown

# main
# develop
# feature

```
---
<br>

# 8. Commit Message コンベンション
```markdown

# feat : 新機能のコミット
# fix : バグ修正のためのコミット
# build : ビルド関連ファイル修正のコミット
# chore : その他細かい修正のコミット(その他変更)
# ci : CI関連設定修正のコミット
# docs : ドキュメント修正のコミット
# style : UIスタイルに関するコミット
# refactor : コードのリファクタリングに対するコミット
# test : テストコードの修正に対するコミット
# init : プロジェクト開始のコミット
# release: リリースへのコミット
# plus : add dependency
# minus : remove dependency

```

# 9. API文書

```markdown
[Like]
- レビューいいねキャンセル
    - endpoint: /api/review/unlike
    - body: `review_id`,　`user_id`
    - method: DELETE
- レビューいいね
    - endpoint: /api/review/like
    - body: `review_id`,　`user_id`
    - method: POST


[Recommendation]
- ユーザー属性に応じたお店推薦機能
    - endpoint: /api/recommend/{user_id}
    - params: `user_id`
    - method: GET


[Restaurant]
- 特定店舗情報照会
    - endpoint: /api/restaurant/{id}
    - params: `id`
    - method: GET
- レストランの追加
    - endpoint: /api/restaurant
    - body: `id`, `score`
    - method: POST
- ユーザーの位置情報に基づく店舗検索機能
    - endpoint: /api/restaurant/{restaurant_id}
    - params: `restaurant_id`
    - method: GET
- 店舗情報検索機能
    - endpoint: /api/search
    - params: `genre`, `area`, `name`
    - method: GET


[Search]
- 店舗検索機能（ジャンル、大地域、中規模地域、店舗名、検索数などを選択して店舗検索が可能）
    - endpoint: /api/search
    - query: `genre`, `area`, `name`, `lat`, `lng`, `start`, `count`
    - method: GET
- ユーザーの位置情報に基づく店舗検索機能
    - endpoint: /api/search/nby
    - query: `lat`, `lng`
    - method: GET


[Review]
- 詳細レビュー照会 (user_id)
    - endpoint: /api/review
    - query: `user_id`
    - method: GET
- レビュー作成
    - endpoint: /api/review
    - body: `score`, `restaurant_id`, `user_id`, `content`
    - method: POST
- レビュー範囲照会
    - endpoint: /api/reviews
    - query: `count`, `page`
    - method: GET
- 詳細レビュー照会 (review_id)
    - endpoint: /api/review
    - query: `review_id`
    - method: GET
- レビュー写真照会
    - endpoint: /api/review/images
    - query: `review_id`
    - method: GET
- レビュー写真のアップロード
    - endpoint: /api/review/image
    - body: `image`
    - method: POST
- 詳細レビュー照会 (restaurant_id)
    - endpoint: /api/review
    - query: `restaurant_id`
    - method: GET


[User]
- ユーザー情報の修正
    - endpoint: /api/user
    - body: `idToken`, `profile_image`, `nickname`
    - method: POST
- ユーザー情報の読み込み
    - endpoint: /api/user
    - query: `user_id`
    - method: GET
- 退会
    - endpoint: /api/user
    - query: `id`
    - method: DELETE
- 新規/既存ユーザーログイン
    - endpoint: /api/user
    - body: `idToken`
    - method: POST


[Follows]
- フォロワーの呼び出し
    - endpoint: /api/following
    - query / params: `user_id`
- フォロワーの呼び出し
    - endpoint: /api/follower
    - query / params: `user_id`


[Story]
- ユーザーストーリーリストの読み込み
    - endpoint: /api/storylist
    - query / params: `user_id`
- 特定のストーリーリスト情報の読み込み
    - endpoint: /api/storylist/{id}
    - query / params:　`id`
- ストーリーリストの作成
    - endpoint: /api/storylist
    - query / params: `user_id`, `story_name`, `review_list(配列)`
- ストーリーリストの修正
    - endpoint: /api/storylist
    - query / params: `id`, `story_name`, `review_list`
- 特定のストーリーリスト ストーリー（レビュー）の読み込み
    - endpoint: /api/story
    - query / params: `story_list_id`
```