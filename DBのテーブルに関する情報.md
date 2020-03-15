* ManagementUser model  
WIP
  
* User model  
## Parameters  
 | column name | field type | description |
 | :-: | :-:| :-: | 
 | **id** | int | 識別id（primary key） | 
 | **admin_rel_id** | foreign key | adminユーザーとのForeign-key | 
 | **measurement_rel_id** | foreign key | UserとMeasurement TableとのForeign-key |  
 | **auth_token** | auth_tokenの型 | ログイン時にもつtoken |  
 | **password** | passwordの型 | パスワード |  
 | **last_login** | datetime | 最後にログインした日時 | 
 | **is_super** | bool | ユーパーユーザーかどうか | 
 | **username** | char(150) | ユーザー名 |  
 | **first_name** | char(30) | 名前 | 
 | **last_name** | char(30) | 名字 |  
 | **email** | email field | メールアドレス | 
 | **is_staff** | bool | スタッフかどうか | 
 | **date_joined** | datetime | 登録した日時 | 
 | **login_count** | int | ログインした回数 | 
 | **which_sex** | char(1) | 性別（M or F） | 
 | **birth_date** | date | 誕生日 | 
 | **age** | int | 年齢 | 
 | **groups** | many-to-many | 所属するグループとのMany-to-Manyのkey | 
 | **user_permission** | many-to-many | 所属するグループのパーミッションのMany-to-Manyのkey | 

* Measurement model  

  
* PnnData model  

  