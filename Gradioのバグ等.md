## ImageEditor
### ImageEditorは単色以外使えない
古いので動くのもあったけど、別のエラーが出たので、こういう認識です。

color_mode fixedでマスク塗るためだけに使っています。
```
image = gr.ImageEditor(height=800,sources=['upload','clipboard'],transforms=[],image_mode='RGBA', layers=False, 
 elem_id="Foreground", type="pil", label="Foreground",brush=gr.Brush(colors=["#888"], color_mode="fixed"))
```

最近、メソッド経由なら更新できることに気づきました。
https://github.com/akjava/GradioJapaneseExamples/wiki/gradio%E3%81%A7%E5%80%A4%E3%81%AE%E6%9B%B4%E6%96%B0-%E5%A4%89%E6%9B%B4#imageeditor%E3%81%AE%E8%89%B2%E3%81%AE%E6%9B%B4%E6%96%B0

## ImageEditorでheightを指定しないと、ペイント切り替えアイコンが消える。

結局、縦長画像とかだと消えますが、**height=800**　とか入れるだけで、だいぶマシになるので入れてます


                    