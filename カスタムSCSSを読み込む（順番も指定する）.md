## material を読み込んだ後に custom.scss を読み込む設定

 
app/assets/application.css を下記のように変更する

```
(-) *= require_tree .      # フォルダ内の.scss の読み込みをしない
    *= require_self
    *= require material
(+) *= require custom      # custom.scss を個別に読み込む
```

