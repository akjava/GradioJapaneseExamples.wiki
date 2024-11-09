## ImageEditorの色の更新
例えば、とあるバグで、ImageEditorの色が変更できない場合は、Color Pickerから可能
<a href="https://github.com/gradio-app/gradio/issues/9066">this</a>

渡すのはObjectの参照だが、Gradioは、値のやりとりしか出来ない？

以下のコードを理解するのに私は時間がかかりました。値を変更するのに、新しくインスタンス作成というのが、受け入れられませんでした。

- image_editor という ImageEditorとpickというColorPickerがある
- pickの変更時に入力でpick、出力先にimage_editorを指定している
- 色が変更時に、color_changedが呼び出され入力の pickのcolorが渡される。
- ImageEditorの属性を変更したい。この場合、変更したい値を持つ、新しいImageEditorを作る。(解釈としては、デフォルトとのdiffが値として渡される?)
- 以下の例だと、editorから、brush属性だけ、切り出されて、outputに指定した、image_editorに渡される。
- image_editorはどこ？って思うが、returnの受け取り先です。関数の中では登場しない。
- 引数にImageも追加して、作ってみたが、逆に不安定になった。最低限の更新内容だけ返すのがいい。

```
def color_changed(color):
    #mode must be RGBA
    editor = gr.ImageEditor(brush=gr.Brush(colors=[color],color_mode="fixed"))
    return editor  

pick=gr.ColorPicker(label="color",value="#888",info="ImageEditor color is broken,pick color from here.reselect paint-tool and draw.")
pick.change(fn=color_changed,inputs=[pick],outputs=[image_editor])
```

## その他
rowの表示の変更も、同様のupdateを使っている。
https://github.com/akjava/GradioJapaneseExamples/wiki/gr.Row#row%E3%81%AE%E8%A1%A8%E7%A4%BA%E3%81%A8%E9%9D%9E%E8%A1%A8%E7%A4%BA

## 古いバージョン
.update()を使うみたい。古い情報はAIが得意なので聞いてみて(Gradio 値の更新方法)
