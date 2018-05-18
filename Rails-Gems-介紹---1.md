* hirb-unicode
  * 意思：用在 `rails console` 將資料用表格呈現
  * 用法：在 `rails console` 裡，輸入 `Hirb.enable` 開啟，會顯示一個 `True` 的訊息，代表成功打開此功能。
* devise
  * 意思：業界常用的使用者登入功能，怎麼使用及安裝，請去 devise 的 github 看喔。
  * 用法：`bundle` 好之後，輸入 `rails generate devise:install` 安裝。
![](https://images0.cnblogs.com/blog/571311/201502/021518584844998.png)
  * 第一點是說：設定寄信時預設的網址。
  * 第二點是說：路由設定首頁。
  * 第三點是說：在共同樣板中，加入動態提示訊息。(第四點請忽略)
  * 第五點是說：產生 devise 提供的預設樣板，以便進一步客製化。
  * 輸入第五點 `rails g devise:views`，產生 devise 提供的預設樣板，以便進一步客製化。sever 請記得要重啟。
  * 使用 devise 提供的指令來產生 User Model，輸入 `rails generate devise user`。
  * 請在 devise_create_user.rb 裡新增一個 `t.string :role` 來驗證是否admin。
  * 都設定好，請記得輸入 `rails db:migrate`
  * 在 controller 加入認證程序，`before_action :authenticate_user!`，登入後就要註冊才可以使用。
  * 在 共用 view/layouts/applications.html.erb 加入給使用者的提示訊息：
    * `<p class="notice"><%= notice %></p>`
    * `<p class="alert"><%= alert %></p>`
* bootstrap (這裡是指最新的 4 版本)
  * 意思：一種 CSS 框架
  * [詳細用法](https://github.com/twbs/bootstrap-rubygem)
  * 用法：
    * 改用 @import 載入 Bootstrap CSS，在`app/assets/stylesheets/application.scss`輸入`@import "bootstrap";`
    * 移除 `*= require` and `*= require_tree`
    * 將 `application.css` 改檔名，改成 `application.scss`
  * 安裝並設定 Bootstrap JavaScript，安裝 gem `gem 'jquery-rails'`，執行 `bundle`
  * 在 * application.js 輸入
    * //= require jquery3
    * //= require popper
    * //= require bootstrap-sprockets
  * 請記得重啟 sever
