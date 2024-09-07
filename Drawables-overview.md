Don't forget to add `implementation "com.github.leodan11.custom-view:drawable:$custom_version"` to your build file

# MaterialBadgeDrawable

Drawable to display a `TextView` with text or numerical content.

## Credits
The badge module is taken from [Badge](https://github.com/nekocode/Badge). Credits go completely to its creator and the people who has contributed with those pull requests.

### Types

There are different types you can use.

| Type | Badge | Type | Badge |
|:-:|:-:|:-:|:-:|
| `TYPE_NUMBER`  | ![TYPE_NUMBER](https://github.com/nekocode/Badge/blob/master/art/number.png) | `TYPE_ONLY_ONE_TEXT` | ![TYPE_ONLY_ONE_TEXT](https://github.com/nekocode/Badge/blob/master/art/single_text.png)  |
| `TYPE_WITH_TWO_TEXT`  | ![TYPE_WITH_TWO_TEXT](https://github.com/nekocode/Badge/blob/master/art/two_text.png) | `TYPE_WITH_TWO_TEXT_COMPLEMENTARY` | ![TYPE_WITH_TWO_TEXT_COMPLEMENTARY](https://github.com/nekocode/Badge/blob/master/art/two_text_complementary.png) |


### Implementation

```kotlin

val drawable = MaterialBadgeDrawable.Builder()
                .type(MaterialBadgeDrawable.TYPE_WITH_TWO_TEXT_COMPLEMENTARY)
                .textOne("LEVEL")
                .padding(dipToPixels(2f))
                .strokeWidth(dipToPixels(1f).toInt())
                .textTwo("10")
                .build()

findViewById<TextView>(R.id.text).text = drawable.toSpannable()

```