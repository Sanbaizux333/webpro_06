# webpro_06のページ遷移図

## 授業内作成物
### じゃんけん関係
#### ページ遷移図
```mermaid
stateDiagram-v2
[*] --> /public/janken.html
/public/janken.html --> /janken:手を選択(1)
/janken --> /janken:手を選択(2)
```

#### (1)のパラメータ

パラメータ名 | 属性 | 内容 | 値
-|-|-|-
hand | text | ユーザの手 | グー/チョキ/パー
win | hidden | 勝利数 | 0
total | hidden | 対戦数 | 0

#### (2)のパラメータ

パラメータ名 | 属性 | 内容 | 値
-|-|-|-
hand | text | ユーザの手 | グー/チョキ/パー
win | hidden | 勝利数 | これまでの勝利数
total | hidden | 対戦数 | これまでの対戦数

### keiyo関係
#### ページ遷移図
```mermaid
stateDiagram-v2
[*] --> /keiyo
[*] --> /public/keiyo_add.html
/keiyo --> /db2.ejs:データベースを表示
/public/keiyo_add.html --> /keiyo_add:データを入力(1)
/keiyo_add --> /db2.ejs:データを登録し，一覧表示
```
#### (1)のパラメータ
パラメータ名 | 属性 | 内容
-|-|-
id | number | データの登録番号
code | text | 駅コード
name | text | 駅の名前

### keiyo2関係
#### ページ遷移図1
```mermaid
stateDiagram-v2
[*] --> /keiyo2
[*] --> /public/keiyo2_add.html
/keiyo2 --> /keiyo2.ejs:データベースを表示
/public/keiyo2_add.html --> /keiyo2_add:データを入力(1)
/keiyo2_add --> /keiyo2.ejs:データを登録し，一覧表示
/keiyo2.ejs --> /keiyo2_detail.ejs:詳細を表示
```
##### (1)のパラメータ
パラメータ名 | 属性 | 内容
-|-|-
id | number | データの登録番号
code | text | 駅コード
name | text | 駅の名前
change | text | 駅の乗り換え線
passengers | text | 駅の利用者数
distance | number | 駅の東京駅からの距離

#### ページ遷移図2
```mermaid
---
    title: 削除処理・相互の遷移を追加した遷移図
    config:
        theme:
        look: classic
---
stateDiagram-v2
    direction LR
    一覧:一覧(1)
    詳細表示:詳細表示(2)
    編集:編集(2)
    新規登録:新規登録(3)

    一覧 --> 詳細表示:/keiyo2/:number
    一覧 --> 新規登録:/keiyo2/create

    詳細表示 --> 削除処理:/keiyo2/delete/:number
    詳細表示 --> 一覧
    詳細表示 --> 編集:/keiyo2/edit/:number

    新規登録 --> 登録処理:post /keiyo2
    登録処理 --> 一覧:render
    新規登録 --> 一覧

    編集 --> 更新処理:post /keiyo2/update/:number
    更新処理 --> 一覧:redirect
    編集 --> 一覧

    削除処理 --> 一覧:redirect
```
##### (1)のパラメータ
パラメータ名 | 属性 | 内容
-|-|-
id | number | データの登録番号
code | text | 駅コード
name | text | 駅の名前

##### (2)のパラメータ
パラメータ名 | 属性 | 内容
-|-|-
code | text | 駅コード
name | text | 駅の名前
change | text | 駅の乗り換え線
distance | number | 駅の東京駅からの距離

##### (3)のパラメータ
パラメータ名 | 属性 | 内容
-|-|-
code | text | 駅コード
name | text | 駅の名前
change | text | 駅の乗り換え線
passengers | text | 駅の利用者数
distance | number | 駅の東京駅からの距離

### hiro関係
#### ページ遷移図
```mermaid
stateDiagram-v2
[*] --> /hiro
[*] --> /public/hiro_add.html
/hiro --> /db3.ejs:データベースを表示
/public/hiro_add.html --> /hiro_add:データを入力(1)
/hiro_add --> /db3.ejs:データを登録し，一覧表示
```
#### (1)のパラメータ
パラメータ名 | 属性 | 内容 | 値
-|-|-|- 
id | number | データの登録番号 | -
genre | text | カードのジャンル | Pアイドル/サポカ
type | text | カードの属性 | やる気/好印象/集中/好調/全力/強気/温存/Vo/Da/Vi
name | text | カードの名称 | -