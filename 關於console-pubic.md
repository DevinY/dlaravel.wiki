D-Laravel的專案預設都是本機的IP，

如果有某專案要讓外面的人可以存取時，如何設定呢?

執行./console public 會將samples/nginx/public-default.conf，nginx的設定，

拷貝到D-Laravel的etc目錄下。

public-default.conf主要設定，公開的ip可以存取。

因此，將專案資料夾，做個軟連結，即可讓外面的人可以透過ip存取我們的專案了。

在sites的資料夾。

舉例，我們有個proj1的專案，在sites目錄中，所以進入sites目錄，執行如下指令。

產生一個軟連結，叫default，連結到我們的proj1上囉。

因為public-default.conf中，設定了default資料夾是可以透過ip存取的，因此輸入主機的IP就可以開啟proj1的網頁了。

<pre>
ln -s proj1 default
</pre>

如果，我們的主機的ip是有域名的，我們想要透過域名的方式存取，
只需簡單修改public-default.conf，再補上域名即可哦。

例如: my-domain.com.tw

#### 修改public-default.conf內容:

<pre>
server_name my-domain.com.tw localhost "~^(\d+\.).+\d$";
</pre>

#### 最後，請記得重載nginx設定。
<pre>
./console reload
</pre>




