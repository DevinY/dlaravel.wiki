為了確保大家可以順利的在Linux的環境下執行D-Laravel，大概需注意的重點就是。
D-Laravel內建執行的使用者uid及gid為1000，您使用的Linux時，您的的uid及gid應為1000。
否則，container就會無權寫入掛載的目錄。

以RedHat的系統就，就我所知，建立的第一個使用者的uid及gid是500。
肯定無法正常執行D-Laravel的。

處理方式其實非常簡單兩種處理方式:
一、弄個uid及gid為1000的使用者來執行D-Laravel。

二、調整dlaravel執行起來後的container內的dlaravel使用者的uid及gid與您登入Linux中登入的uid及gid相同。
例如:我在GCE的ubuntu環境，啟動D-Laravel後，直接調整dlaravel的uid及gid.

這是我的GCE上的sample，步驟如下:
1. docker-compose exec php bash (在D-Laravel啟動的狀態，進入container內，在container中的身份是root)
2. 直接使用vi /etc/password，修改dlaravel使用者的uid(1001)及gid(1002)，原本都為1000。
dlaravel:x:1001:1002::/home/dlaravel:
3. Ctrl+D可離開container。
4. 用docker commit這次的變更。(如果您不懂如何commit變更的image請自行Goolge學一下)
5. 使用./console restart動啟(D-Laravel提供的簡易指令)


