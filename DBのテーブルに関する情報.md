* ManagementUser model  
WIP
  
* User model  
## Parameters  
 | column name | field type | description |
 | --- | --- | --- | 
 | **id** | int |  | 
 | **admin_rel_id** | foreign key |  | 
 | **measurement_rel_id** | foreign key |  |  
 | **auth_token** | auth_tokenの型 |  |  
 | **password** | passwordの型 |  |  
 | **last_login** | int |  | 
 | **is_super** | bool |  | 
 | **username** | char(150) |  |  
 | **first_name** | char(30) |  | 
 | **last_name** | char(30) |  |  
 | **email** | email field |  | 
 | **is_staff** | bool |  | 
 | **date_joined** | datetime |  | 
 | **login_count** | int |  | 
 | **which_sex** | char(1) |  | 
 | **birth_date** | date |  | 
 | **age** | int |  | 
 | **groups** | many-to-many |  | 
 | **user_permission** | many-to-many |  | 

* Measurement model  

  
* PnnData model  

  