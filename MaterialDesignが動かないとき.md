## フォームのCSSがうまく当たらない（リロードが必要になる）とき

TurboLinksが邪魔してます。

TurboLinksについての詳細はググってください。


## TurboLinksを無効化する手順

app/assets/javascripts/application.js を編集する

```
(-) //= require turbolinks  #この行を削除またはコメントアウト
```

app/views/layouts/application.html.erb を編集する
```
(-) <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track' => true %>
(-) <%= javascript_include_tag 'application', 'data-turbolinks-track' => true %>

(+) <%= stylesheet_link_tag    'application', media: 'all' %>
(+) <%= javascript_include_tag 'application' %>
```
