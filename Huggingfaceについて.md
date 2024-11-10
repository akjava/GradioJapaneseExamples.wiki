Gradioを扱う上でよくあること、やや専門的かも
## 画像ファイルと1MB
1MB超えると、LFS推奨になって面倒。
pngとか気をつけよう

## 画像フォーマット
formartはjpegの拡張子がjpeg?で面倒なことになる

## lfs
commitやり直すはめになるので、lfsが発生しそうなのは、あらかじめ登録しておこう
```
git lfs install
git lfs track *.task
```

ちなみに、commitのリセットは、以下のようになる。(hardでリセットすると、ファイルも消えて大惨事になるので注意)
```
git log
git reset ***
```
## pinとshort description
- pinは、一覧で一番上に表示するかどうか？
- short descriptionは、短い説明文
README.md に以下を追加

short_descriptionは、40か50超えるとエラーになる(pushできない)
```
short_description: doc of img2img good for creating consistent animation
pinned: true
```