## よく使う機能  
* ディレクトリを指定してアプリを作成するときのコマンド  
mkdir ./directory_name/appname  
django-admin startapp appname ./directory_name/appname  
  
## django-extensions の Job 機能を利用する場合  
* settings.py の INSTALLED_APPS に 'django_extensions' を追加する．  
* アプリに対してJob を追加するときのコマンド  
python3 manage.py create_jobs appname  
(appnameには'./directory/appname'のようにパスを書く必要はなく，単にアプリの名前を書けばよい)  
  
## Django の makemigrations が mysql に反映されない場合の注意点  
* docker の api コンテナが自分のディレクトリにマウントされているか（自分が立ち上げたコンテナか）を確認する．  
(別の人が立ち上げたコンテナであった場合，自分が新しいイメージを build し，コンテナを起動する．)
*  すべての "app/migrations/" 下のファイルを削除する．(rm -r api/*/migrations/*)  
* db のコンテナに入り("docker exces -t -i api_db_1 bash") mysql に接続して("mysql -u root -p")，データベースを削除し("drop database dev_x;" and)，新しいデータベースを作る．("CREATE DATABASE dev_x;")  
* api のコンテナに入り，もう一度 "python3 manage.py makemigrations"を実行する． 
  
## Django データベースの操作に関する参考URL  
https://qiita.com/okoppe8/items/66a8747cf179a538355b  
  
## DjangoのShellの操作について  
* 起動  
python3 manage.py shell  
* 終了  
exit()  
* モデルクラスをimportすること   
  
## クエリセットに関して 
### foreign-key、many-to-manyやmany-to-oneで結びついたテーブルのidを取得する方法について  
* foreign-keyに関して（book modelとpublisher modelが"n : 1"の関係にある場合）  
```php
publisher = book.publisher
```
  
* many-to-manyに関して(book modelとauthorモデルが"n : m"の関係にある場合)  
```php
author = book.author.all()
```
  
* many-to-oneの関係にある場合（publisher 1 : book n）
```php
book = publisher.book_set.all()
```
  
## Dump data, Load dataについて  
* dump data  
以下のコマンドで、DBに保存されているappのレコードをdump fileに書き出すことができる。（形式はjson以外にもxml, yamlが選択可能）  
```
python manage.py dumpdata {app_name} > {app_name}.json
```  
* load data  
dumpdataコマンドで書き出したdump fileをapp directory直下のfixturesというディレクトリ内に配置すれば、以下のコマンドでDBにレコードを作成できる。  
```
python manage.py loaddata {app_name}.json
```
### 条件を用いたクエリの取得  
* AND条件で取得  
products = Product.objects.filter(name="hoge", size="L")  
* IN条件で取得（単一のカラムに対して複数の条件で検索したい場合）  
products = Product.objects.filter(name__in=["hoge", "fuga"])　　
* OR条件で取得（複数のカラムに対してそれぞれの条件で検索したい場合）  
from django.db.models import Q
products = Product.objects.filter(Q(name="hoge") | Q(age=30))  
参考URL  
https://qiita.com/uenosy/items/54136aff0f6373957d22  
  
* あるテーブルにセットされているfieldの確認コマンド  
```
user._meta.get_fields()
```

## Testについて  
* コマンド  
Python3 manage.py test directory.appname.tests  
* MySQLにおいてユーザーへのアクセス権限の付与  
GRANT ALL PRIVILEGES ON test_database.* TO dev_x_user;  
* Testに関する注意点  
Testを実行すると１回毎にデータベースが作成、消去される。  
Test内のメソッドが１つ実行されるごとにDBにオブジェクトが生成されるが、メソッドが終了すると削除される。ただし、
idの数字は初期化されず、前のメソッドで作成されたidからの連番となる。
そのため、メソッド内でどのidのオブジェクトが作成されたかについて注意が必要。  
また、メソッドの実行される順番もソースコードの記述順ではないので、注意が必要。  
  
## Django REST frameworkのAuthenticationについて    
* authtoken のインポート 
settings.pyに書きを追記。  
```php
INSTALLED_APPS = (
    # .......
    'rest_framework.authtoken',
)
```
* 下記のモジュールのimportと関数をaccount/models.pyに記述すれば、userのcreate時に自動でtokenが発行されて保存される。  
```php
from django.conf import settings
from django.db.models.signals import post_save
from django.dispatch import receiver
from rest_framework.authtoken.models import Token

@receiver(post_save, sender=settings.AUTH_USER_MODEL)
def create_auth_token(sender, instance=None, created=False, **kwargs):
    if created:
        Token.objects.create(user=instance)
```
  
* tokenを取得するurl patternの作成  
下記のスクリプトをurls.pyに追記すれば良い。（config/urls.pyに記述）  
```php
from rest_framework.authtoken import views
urlpatterns += [
    url(r'^api-token-auth/', views.obtain_auth_token)
]
```
  
* username、passwordを含むjsonファイルをPOSTするとusernameに対応するトークンが返却される  
```php
curl -v -H "Accept: application/json" -H "Content-type: application/json" -X POST -d '{"username":"test","password":"111111"}' https://127.0.0.1:8000/api/api-token-auth/
```
  
* トークンが必要なURIに対して、クライアントからリクエストを投げる際は、以下のようにトークンをHttp HeaderのAuthorizationにつめてあげればOK  
```php
curl -X GET http://127.0.0.1:8000/api/example/ -H 'Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b'
```
  
* settings.pyに下記を追記すると、デフォルトですべてのURIへのリクエストに対してトークンの認証を行うようになる　　
```php
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework.authentication.TokenAuthentication',
    ),
    'DEFAULT_PERMISSION_CLASSES': (
        'rest_framework.permissions.IsAuthenticated', )
}
```
  
* 一部のURIで認証方法を変えたい場合は、以下の例のように独自のAuthenticationクラスを定義してその中に認証処理を書き、viewクラスにそのクラスを指定してやればよい(authentication.pyを各appの直下に置き、views.pyでクラスをインポート) 
```php
class FooAuthentication(authentication.BaseAuthentication):
    def authenticate(self, request):
        # POSTの時はデフォルトの固定トークンを評価する
        if request.method == 'POST':
            default_token = request.META.get('HTTP_DEFAULT_TOKEN')
            try:
                token = System.objects.get(key='HTTP_DEFAULT_TOKEN')
            except Token.DoesNotExist:
                raise exceptions.AuthenticationFailed('error')

            if default_token != token.value:
                raise exceptions.AuthenticationFailed('error')

            return None
        # POST以外できたときは、登録値ごとに発行した認証トークンを評価する
        else:
            auth_token = request.META.get('HTTP_AUTHORIZATION')
            if not auth_token:
                raise exceptions.AuthenticationFailed('Authentication token is none')
            try:
                user = Token.objects.get(key=auth_token.replace('Token ', ''))
            except Token.DoesNotExist:
                raise exceptions.AuthenticationFailed('error')

            return (user.user, None)
```  
  
* 下記のように、views.py に記述すれば良い。
```php
from . import authentication.py
class FooViewSet(viewsets.ModelViewSet):
    queryset = Foo.objects.none()
    serializer_class = FooSerializer
    authentication_classes = (FooAuthentication, )

    # .......
```
## Modelのcreate関数のオーバーライドについて。下記の2つの手法がある。推奨は手法2の方。  
* 手法1  
```php
from django.db import models

class Book(models.Model):
    title = models.CharField(max_length=100)

    @classmethod
    def create(cls, title):
        book = cls(title=title)
        # do something with the book
        return book

book = Book.create("Pride and Prejudice")
```
  
* 手法2  
```php
class BookManager(models.Manager):
    def create_book(self, title):
        book = self.create(title=title)
        # do something with the book
        return book

class Book(models.Model):
    title = models.CharField(max_length=100)

    objects = BookManager()

book = Book.objects.create_book("Pride and Prejudice")
```
  
# 参考になるサイト
* Django
https://ccbv.co.uk/projects/Django/2.2/  
* Django REST  
http://www.cdrf.co/