# [ESGForum](http://15.165.129.233/)

<div align="center" style="display:flex;">
    <img src="https://github.com/ESGForumWebSiteDev/project_ESGForumWebSiteDev_main-deployment-repo/assets/102473964/aa269fc8-41b9-4b4e-84bf-d3b602a0e37e" width="100" alt="logo"/>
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
![stru](https://github.com/ESGForumWebSiteDev/project_ESGForumWebSiteDev_main-deployment-repo/assets/55650732/6570734f-2be8-4e08-b1c4-161baaec9e38)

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
[Login]
- ログイン (Login)
　　  - endpoint: `/api/auth/login`
　　  - method: POST
　　  - request body: `email`, `password`
- ログアウト (Logout)
    - endpoint: `/api/auth/logout`
    - method: POST
- アクセストークン更新 (Refresh Token)
    - endpoint: `/api/auth/refresh_token`
    - method: POST
    - request body: `refreshToken`
- 新規登録 (Register)
    - endpoint: `/api/auth/register`
    - method: POST
    - request body: `name`, `affiliation`, `email`, `password`


[Business]
- ビジネス一覧取得 (Get Business List)
    - endpoint: `/api/business`
    - method: GET


[User]
- プロフィール情報取得 (Get Profile Information)
    - endpoint: `/api/profile`
    - method: GET


[Committee]
- コミットメンバー取得 (Get Committee Members)
    - endpoint: `/api/getMember`
    - method: GET


[Admin]
- 管理者チェック (Check if Admin)
    - endpoint: `/api/isAdmin`
    - method: GET


  [Statistical data] (管理者権限が必要)
  - 総委員会数取得 (Get Total number of committees)
      - endpoint: `/api/committees/count`
      - method: GET

  - 総会員数取得 (Get Total number of members)
      - endpoint: `/api/members/count`
      - method: GET


  [Committee] (管理者権限が必要)
  - 委員会一覧取得 (Get Committee List)
      - endpoint: `/api/committees`
      - method: GET

  - 委員会の追加 (Add Comittee)
      - endpoint: `/api/committees`
      - method: POST
      - request body: 
          - `name` (string): 委員会の名前
          - `explanation` (string): 委員会の説明

  - 委員会ページ取得 (Get Comittee)
      - endpoint: `/api/committee/{id}`
      - method: GET

  - 委員会情報の修正 (Update Comittee)
      - endpoint: `/api/committee/{id}`
      - method: PUT
      - request body: 
          - `name` (string): 委員会の名前
          - `explanation` (string): 委員会の説明

  - 委員会の削除 (Delete Comittee)
      - endpoint: `/api/committee/{id}`
      - method: DELETE


  [Committee's Member] (管理者権限が必要)
  - 委員会の会員一覧取得 (Get Committee's member List)
      - endpoint: `/api/committee/{id}/members`
      - method: GET

  - 委員会の会員追加 (Add Committee's member)
      - endpoint: `/api/committee/{id}/members`
      - method: POST
      - request body:
          - `name` (string): 会員の名前
          - `explanation` (string): 会員の説明

  - 委員会の会員修正(委員長の任命) (Update Committee's member)
      - endpoint: `/api/committee/{c_id}/members/{m_id}`
      - method: PUT

  - 委員会の会員削除 (Delete Committee's member)
      - endpoint: `/api/committee/{c_id}/members`
      - method: DELETE
      - request body: 
          - `ids`(number[]): 削除する委員会の会員のID配列


  [Forum's Member] (管理者権限が必要)
  - サイト登録申請者一覧取得 (Get Applicant list)
      - endpoint: `/api/applicants`
      - method: GET

  - フォーラムの会員一覧取得 (Get Member list)
      - endpoint: `/api/members`
      - method: GET

  - フォーラムの会員追加 (Add Member)
      - endpoint: `/api/members`
      - method: POST
      - request body:
          - `name`(string): 会員の名前
          - `affiliation`(string): 会員の所属

  - フォーラムの会員の情報修正 (Update Member)
      - endpoint: `/api/members`
      - method: PUT
      - request body:
          - `id`(integer): 会員番号
          - `note`(string): 会員のフォーラムでの役職

  - フォーラムの会員削除 (Delete Member)
      - endpoint: `/api/members`
      - method: DELETE
      - request body: 
          - `ids`(number[]): 削除するフォーラムの会員のID配列

  - サイト登録申請者の登録申請許可 (Approve Applicant)
      - endpoint: `/api/approval`
      - method: PUT

  - サイト登録申請者の登録申請拒絶 (Reject Applicant)
      - endpoint: `/api/rejection`
      - method: PUT
```