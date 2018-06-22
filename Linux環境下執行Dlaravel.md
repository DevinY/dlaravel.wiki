為了確保大家可以順利的在Linux的環境下執行D-Laravel，大概需注意的重點就是。

使用Linux時，D-Laravel並不允許使用root的身份執行，
請使用的uid及gid應為1000的使用者來執行D-Laravel。

您可以查看，您目前使用的Linux系統uid及gid為多少。
可以在終端機輸入id查看。
<pre>
devin@ubuntu:~$ id
uid=1000(devin) gid=1000(devin) groups=1000(devin),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),110(lxd),115(lpadmin),116(sambashare),999(docker)
</pre>

強烈建議，請建立一個uid為1000的使用者，來執行D-Laravel。

如果您無法使用uid為1000的使用者來執行D-Laravel，您需變更d-laravel的owner:

https://www.ccc.tc/article/d-laravel-chowner


