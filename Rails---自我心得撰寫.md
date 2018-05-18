* Namespace這個方法，稱為命名空間，他會在 Controller、網址以及 URL Helper 加上前置名稱，很長應用來做後台介面。
* `rails g controller posts`，並定是小寫且複數，會產生 posts_controller.rb 及 views 頁面。
* `rails g model Post`，並定是大寫且單數，請務必要把欄位順便輸入。
  * 舉例：`rails g model Post title:string content:text`
* CRUD 是 Create（新增）, Read（讀取）, Update（更新） 跟 Delete（刪除） 四個字的縮寫，對 Rails 來說，開發 CRUD 應用程式可以說是它的強項，甚至用 Scaffold 一行指令就搞定。
* 如在 Rails 專案裡新增 css 屬性及用法，請新增`stylt.scss`檔案，並且要在`application.scss`掛載`@import "style.scss";`。