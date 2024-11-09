## ボタンのラベルを変更
直接変更は無理あるいはわからない。

複数用意して、表示・非表示を切り替えることにしている。
```
def update_button_label(image):
    if image == None:
        return  gr.Button(visible=bool(0)),gr.Button(visible=bool(1))
    else:
        return  gr.Button(visible=bool(1)),gr.Row(visible=bool(0))

btn1 = gr.Button("Face Crop", elem_id="run_button",variant="primary")
btn2 = gr.Button("Face Replace", elem_id="run_button2",variant="primary",visible=False)

# event処理も２つなのでonを使う
    gr.on(
        [btn1.click,btn2.click],
        fn=process_images, inputs=[image,replace_image,box_type,fill_color_mode,fill_color,custom_color,image_size,sharpen_image,sharpen_value], outputs =[image_out], api_name='infer'
    )
```   