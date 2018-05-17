* Namespace這個方法，稱為命名空間，他會在 Controller、網址以及 URL Helper 加上前置名稱，很長應用來做後台介面。
* `rails g controller posts`，並定是小寫且複數，會產生 posts_controller.rb 及 views 頁面。
* `rails g model Post`，並定是大寫且單數，請務必要把欄位順便輸入。
  * 舉例：`rails g model Post title:string content:text`