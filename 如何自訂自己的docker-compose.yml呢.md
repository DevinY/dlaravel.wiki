**一、第一次使用時，可用./console的bash，建立custom的設定檔的連結**

<pre>./console custom</pre>

lrwxr-xr-x 1 devin staff 29 9 11 15:21 docker-compose.yml -> etc/docker-compose-custom.yml

**二、用編輯器修改docker-compose.yml，或擴充images**
註: 這裡的docker-compose.yml指的是連結到docker-compose-custom.yml的檔案。

**三、使用./console指令測試**

<pre>./console up</pre>

請勿直接更動docker-compose-normal.yml或docker-compose-random.yml，這兩個是預設的樣版檔案。
如果直接更動這兩個檔案，執行git pull更新時，可能會發生衝突的情況，會需要進行merge.