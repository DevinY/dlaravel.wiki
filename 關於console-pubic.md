D-Laravel的專案預設都是本機的IP，
如果有某專案要讓外面的人可以存取時，如何設定呢?

執行./console public 會將samples/nginx/public-default.conf，nginx的設定，

拷貝到D-Laravel的etc目錄下。

public-default.conf主要設定，公開的ip可以存取。

因此，將專案資料夾，做個軟連結，即可讓外面的人可以透過ip存取我們的專案了。
在sites的資料夾。

舉例，我們有個proj1的專案，在sites目錄中，所以進入sites目錄，執行如下指令。

<pre>
ln -s proj1 default
</pre>

如果，我們的主機是有域名的，我們想要透過域名的方式存取，只需調整public-default.conf即可。

例如: my-domain.com.tw

<pre>
server_name my-domain.com.tw localhost "~^(\d+\.).+\d$";
</pre>

最後，請記得重載nginx設定。
<pre>
./console reload
</pre>




