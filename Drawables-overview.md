Don't forget to add `implementation "com.github.leodan11.custom-view:drawable:$custom_version"` to your build file

### DrawableBadge

Drawable to display a `ImageView` with numerical content.
```kotlin

val bitmap = Bitmap()

val badge = DrawableBadge.Builder(context)
                .textColor(R.color.white)
                .badgeColor(R.color.purple_500)
                .bitmap(bitmap)
                .build()

binding.imageView.setImageDrawable(badge.get(3))
```


### MaterialBadgeDrawable

Drawable to display a `TextView` with text or numerical content.

> Credits: The badge module is taken from [Badge](https://github.com/nekocode/Badge). Credits go completely to its creator and the people who has contributed with those pull requests.

* Types

There are different types you can use.

| Type | Badge | Type | Badge |
|:-:|:-:|:-:|:-:|
| `TYPE_NUMBER`  | ![TYPE_NUMBER](https://github.com/nekocode/Badge/blob/master/art/number.png) | `TYPE_ONLY_ONE_TEXT` | ![TYPE_ONLY_ONE_TEXT](https://github.com/nekocode/Badge/blob/master/art/single_text.png)  |
| `TYPE_WITH_TWO_TEXT`  | ![TYPE_WITH_TWO_TEXT](https://github.com/nekocode/Badge/blob/master/art/two_text.png) | `TYPE_WITH_TWO_TEXT_COMPLEMENTARY` | ![TYPE_WITH_TWO_TEXT_COMPLEMENTARY](https://github.com/nekocode/Badge/blob/master/art/two_text_complementary.png) |


* Implementation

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

### TextDrawable

This light-weight library provides images with letter/text. It extends the Drawable class thus can be used with existing/custom/network ImageView classes.

> Credits: The module is taken from [TextDrawable](https://github.com/amulyakhare/TextDrawable). Credits go completely to its creator and the people who has contributed with those pull requests.

* Creating the View

``` xml
<ImageView 
      android:layout_width="60dp"
      android:layout_height="60dp"
      android:id="@+id/image_view" />
```

Then

```java

TextDrawable drawable = TextDrawable.builder().buildRect("A", Color.RED);
ImageView image = (ImageView) findViewById(R.id.image_view);
image.setImageDrawable(drawable);

```


