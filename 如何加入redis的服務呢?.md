如果我們要使用redis應該如何設定。

**一、加入自己的自訂的docker-compose-custom.yml檔。**

例如: 可以用指令，拷貝docker-compose-normal.yml成為docker-compose-custom.yml

<pre>cp docker-compose-normal.yml docker-compose-custom.yml</pre>

因為docker-compose-custom.yml不會進行版本控制，

因此您可以隨意的修改這個設定檔，調整成為你想要的設定。

**二、修改 docker-compose-custom.yml設定**

很簡單的在docker-compose-custom.yml下加入
<pre>
redis:
 image: redis
 hostname: redis
</pre>
上方第一個redis:代表了docker-compose的服務名稱

image: redis則是說，我要用最新的docker-hub上的redis官方image.

hostname: redis，只是讓我們官方的dokcer-compose命令時較方便，不用打container的名稱，只要打hostname即可。

例如我可以使用(下方只是舉例，設定過程不需執行下方這行)

<pre>docker-compose exec redis bash</pre>

**三、完成後，調整為自訂的docker-compose設定檔**

<pre>./console custom</pre>

**四、再執行./console restart 重啟，看看設定是否有成功。**
如果我們執行./console ps即可以看到, 6379 port是啟動的
<pre>
     Name                    Command               State              Ports            
--------------------------------------------------------------------------------------
laravel_db_1      docker-entrypoint.sh mysqld      Up      127.0.0.1:3306->3306/tcp    
laravel_php_1     php-fpm                          Up      9000/tcp                    
laravel_redis_1   docker-entrypoint.sh redis ...   Up      6379/tcp                    
laravel_web_1     nginx -g daemon off;             Up      443/tcp, 0.0.0.0:80->80/tcp 
</pre>

**五、完成最後Laravel Project所需的設定步驟。**
再來進入到Laravel專案中，將.env的

把REDIS_HOST改為redis(因為我們上方自訂的docker-compose的servcie name為redis)。

<pre>REDIS_HOST=redis</pre>

然後到專案的config/session.php修改，採用redis

<pre>'driver' => env('SESSION_DRIVER', 'redis'),</pre>

最後，記得我們要透過composer安裝所需的依賴套件。

如果電腦無法執行composer，就進入到container中，可以透過./console快速進入php的container

然後cd到專案目錄，再執行下方指令即可安裝

<pre>composer require predis/predis</pre>

以上就搞定了，Laravel開發的redis簡易設定囉。