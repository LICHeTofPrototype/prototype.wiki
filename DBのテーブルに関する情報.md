## ManagementUser model  
WIP
  
## User model  

 | column name | field type | description | related model |
 | :-: | :-: | :-: | :-: |
 | **id** | int | 識別id（primary key） |  |
 | **admin_rel_id** | many-to-one | adminユーザーとのForeign-key | admin.logentry |
 | **measurement_rel_id** | many-to-one | UserとMeasurement TableとのForeign-key | Measurement |
 | **auth_token** | one-to-one | ログイン時にもつtoken | auth_token |
 | **password** | char | パスワード |   |
 | **last_login** | datetime field | 最後にログインした日時 |  |
 | **is_super** | bool | ユーパーユーザーかどうか |  |
 | **username** | char(150) | ユーザー名 |   |
 | **first_name** | char(30) | 名前 |  |
 | **last_name** | char(30) | 名字 |   |
 | **email** | email field | メールアドレス |  |
 | **is_staff** | bool | スタッフかどうか |  |
 | **date_joined** | datetime field | 登録した日時 |  |
 | **login_count** | int | ログインした回数 |  |
 | **which_sex** | char(1) | 性別（M or F） |  |
 | **birth_date** | date field | 誕生日 |  |
 | **age** | int | 年齢 |  |
 | **groups** | many-to-many | 所属するグループとのMany-to-Manyのkey | Group |
 | **user_permission** | many-to-many | 所属するグループのパーミッションのMany-to-Manyのkey | Permission |

## Measurement model  
 | column name | field type | description | related model |
 | :-: | :-:| :-: | :-: |
 | **id** | int | 識別id（primary key） |  |
 | **user** | foreign key | User modelの特定のユーザーのid | User |
 | **start_time** | datetime field | 測定を開始した日時 |  |
 | **finish_time** | datetime field | 測定を終了した日時 |  |
 | **location** | char | 測定した場所 |  |
 | **pnndata** | many-to-one | pnn dataのid | PnnData |  
  
## PnnData model  
 | column name | field type | description | related model |
 | :-: | :-:| :-: | :-: |
 | **id** | int | 識別id（primary key） |  |
 | **measurement** | foreign key | Measurement modelの特定のmeasurementのid | Measurement |
 | **pnn_time** | time field | pnn data の測定時の時間 |  |
 | **pnn_data** | float | pnn data |  |  
  