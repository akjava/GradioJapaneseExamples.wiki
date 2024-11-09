## Rowの表示と非表示
モードの切替をrowのvisibleでしている。

interactiveも同様な処理でenable/disable切り替え可能

```
def update_visible(fill_color_mode):
     if fill_color_mode:
        return  gr.Row(visible=bool(0)),gr.Row(visible=bool(1))
     else:
        return  gr.Row(visible=bool(1)),gr.Row(visible=bool(0))

fill_color_mode = gr.Checkbox(label="Fill Color Mode",value=False)
                        row1 = gr.Row(equal_height=True)
                        row2 = gr.Row(equal_height=True,visible=False)
                        fill_color_mode.change(update_visible,fill_color_mode,[row1,row2])
                        
                        with row1:
                            image_size = gr.Slider(
                            label="Image Size",info = "cropped face size",
                            minimum=8,
                            maximum=2048,
                            step=1,
                            value=1024,
                            interactive=True)

                            sharpen_image = gr.Checkbox(label="sharpen image")
                            sharpen_value = gr.Slider(
                            label="sharp value",info = "how many sharpen when upscaled",
                            minimum=0.00,
                            maximum=2,
                            step=0.01,
                            value=1.5,
                            interactive=True)
                        with row2:
                            
                            fill_color = gr.Dropdown(label="fill color",choices=["black","white","red","brown","pink","custom"])
                            custom_color = gr.ColorPicker(label="custom color",value="rgba(250, 218, 205, 1)")
```   