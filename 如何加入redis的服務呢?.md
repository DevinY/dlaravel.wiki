**你可以參考新版本的D-Laravel設定方式，使用.env檔來載入多個YAML檔(D-Laravel v1.2.13):**

https://www.ccc.tc/article/using-multiple-docker-compose-yaml-files-from-different-folder

=======下方為舊版本說明=======

如果我們要使用redis應該如何設定。(此文件已更新到D-Laravel v1.0.0 或 以上的版本)

**一、加入自己的自訂的docker-compose-custom.yml檔。**

先執行./console custom，確認我們將docker-compose.yml link設定到了自訂的設定檔上
<pre>./console custom</pre>
再來可用編輯器，貼上service/redis.yml的設定加到docker-compose.yml

因為docker-compose-custom.yml不會進行版本控制，

因此您可以隨意的修改這個設定檔，調整成為你想要的設定。

**二、修改 docker-compose-custom.yml設定**

很簡單的在docker-compose-custom.yml下加入
<pre>
 redis:
  image: redis
  ports:
      - "127.0.0.1:6379:6379"
  networks:
    - dlaravel_net
</pre>

**三、完成後，調整為自訂的docker-compose設定檔**
如果要讓自己的host可連redis要開啟的port補
- "127.0.0.1:6379:6379"
注意Redis只接開對外，非常容易被入侵:
The Redis security model is: “it’s totally insecure to let untrusted clients access the system, please protect it from the outside world yourself”. The reason is that, basically, 99.99% of the Redis use cases are inside a sandboxed environment. Security is complex. Adding security features adds complexity. Complexity for 0.01% of use cases is not great, but it is a matter of design philosophy, so you may disagree of course.

**四、再執行./console restart 重啟，看看設定是否有成功。**
如果我們執行./console ps即可以看到, 6379 port是啟動的
<pre>
/Users/devin/dlaravel
     Name                    Command               State                                              Ports                                             
-------------------------------------------------------------------------------------------------------------------------------------------------------
laravel_db_1      docker-entrypoint.sh mysqld      Up                                                                                                   
laravel_php_1     docker-php-entrypoint php-fpm    Up                                                                                                   
laravel_redis_1   docker-entrypoint.sh redis ...   Up                                                                                                   
laravel_web_1     nginx -g daemon off;             Up      127.0.0.1:3306->3306/tcp, 0.0.0.0:443->443/tcp, 127.0.0.1:6379->6379/tcp, 0.0.0.0:80->80/tcp 
</pre>

**五、完成最後Laravel Project所需的設定步驟。**
再來調整Laravel 5.4中的.env設定採用redis即可，例如: SESSION_DRIVER及CACHE_DRIVER。

<pre>
CACHE_DRIVER=redis
SESSION_DRIVER=redis

REDIS_HOST=redis
</pre>

最後，記得我們要透過composer安裝所需的依賴套件。

如果電腦無法執行composer，就進入到container中，可以透過./console快速進入php的container

然後cd到專案目錄，再執行下方指令即可安裝

<pre>composer require predis/predis</pre>

以上就搞定了，d-laravel上使用redis簡易設定囉。