![](https://railsbook.tw/images/chapter10/mvc.png)
1. 當有使用者輸入網址，連到你的網站的時候，第一關會遇到的是路徑對照表（Route，檔案：`config/routes.rb`）。
2. 在這個路徑對照表裡，記錄著這個網站對外開放的路徑對照表。Rails 會根據使用者輸入的網址及參數，比對這個路徑對照表的資料，告訴你應該去找哪個 Controller 上的哪個 Action；或是如果在對照表裡查不到對應的資料，就會告訴你 `HTTP 404` 找不到頁面。
3. 在 Controller 上通常會有一個以上的 Action，這些 Action 說穿了就是一般 Ruby 裡的方法（method）而已。透過路徑對照表，找到了對應的 Action，這個 Action 會決定要做什麼事。
4. 舉例個子來說，在這個 Action 可能會需要查閱「目前所有的商品列表」，接著它就會去請 Model 幫忙查資料。
5. Model 本身並不是資料庫，但它可以幫你把你跟 Model 說的「人話」轉成資料庫看得懂的資料庫查詢語言（Structured Query Language，簡稱 SQL）。
6. 透過 SQL，Model 可以跟資料庫取得你想要的資料。
7. Model 把這包資料交回 Controller/Action 手上。
8. 雖然 Controller/Action 拿到資料了，但目前這包東西還沒美化、整理過，還不適合給使用者看，所以 Controller/Action 還需要跟 View 借一下畫面，讓資料更適合使用者閱讀。
9. Controller/Action 把資料跟 View 的畫面組合，最後呈現給使用者看。