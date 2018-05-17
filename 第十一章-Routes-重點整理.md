* Route 是整個網站對外公開的網站路徑對照表，當使用者連上你的網站的時候，Rails 會解析使用者所輸入的網址及參數，再根據解析的結果，去找到該負責處理的單位（哪個 Controller 跟 Action）。
* 資源 Resource
  * 要符合 RESTful 的網址設計，除了自己一條一條寫之外，更建議直接使用 Rails 提供的 resources 方法。就會發現，這樣短短一行 resources :users，Rails 就幫你做出 8 條不同的路由並且對應到 Controller 的 7 個方法。
  * 在 `rails routes` 指令所秀出來的各項資訊中，有一欄叫 `Prefix`：
    * 它在後面接上 _path 或 _url 後可以變成「產生相對應的路徑或網址」的 View Helper。如果是站內連結，通常會使用 _path 寫法來產生站內的路徑。
    * 通常在寄發 Email 的時候會在信件內容裡使用 _url 的完整路徑寫法。
* resources 方法可以便利做出 CRUD 相對應的路由，但這個方法一口氣就會做出 8 個。如果有時候不需要這麼多，舉個例子來說，如果一般使用者不需要對商品有「新增」、「修改」及「刪除」功能，僅需要「檢視」功能，可以使用 only 或 except 參數來調整產生的路由數量：
    * `only` 跟 `except` 兩種寫法剛好是相反效果，可視需求挑選寫起來比較簡短的。
* 如果覺得 Resources 內建的路徑不夠用…
  * 可使用 collection 或是 member 方法。
    * collection 方法，是用 Get 的方法，得到一個新的頁面。
    * member 方法，是用 Post 的方法，帶有一個 id 的值，然後在現有的一個頁面，做一個動作。
    * 它的方法是 POST，一般連結是使用 GET 方法，所以出現 Route 找不到是正常的。要能正確的連上頁面，除了路徑正確之外，動作（Verb）也要正確。
* 在做後台的時候，會更常使用 namespace 方法來把 resources 包起來，隔出後台專屬的路徑：
  * 可以看得出來原來的路由在前面通通加上了 admin，同時對應的 Controller 也變得不一樣了。