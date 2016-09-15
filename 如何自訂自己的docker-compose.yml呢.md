**一、先拷出自己的設定檔，命名為docker-comose-custom.yml 在laravel-dev的資料夾下**

<pre>cp docker-compose.yml docker-compose-custom.yml</pre>

**二、用編輯器修改自己想要的樣子，或擴充images**

**三、使用./console的bash，調整設定檔的連結**

<pre>./console custom</pre>

lrwxr-xr-x 1 devin staff 29 9 11 15:21 docker-compose.yml -> etc/docker-compose-custom.yml

**四、使用./console指令測試**

<pre>./console up</pre>