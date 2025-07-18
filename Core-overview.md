
# OmniSpan

> Credits: This is just an updated version of [Android Spantastic](https://github.com/wellingtoncabral/android-spantastic) and applying some of the active pull requests in it. 
> Credits go completely to its creator and the people who has contributed with those pull requests.

## Supported Spans
`absoluteSize` `align` `background` `bold` `bullet` `clickable` `drawableMargin` `foreground` `iconMargin` `image` `italic` `leadingMargin` `lineHeight` `mask` `monospace` `quote` `relativeSize` `sansSerif` `scaleX` `serif` `strike` `style` `subscript` `superscript` `tab` `textAppearance` `typeface` `underline` `url`.

## How to use
Use the `createOmniSpan{}` builder to decorate texts from the `SpantasticBuilder` context.\
This method will return a `SpannableStringBuilder`.

<img src="https://github.com/wellingtoncabral/android-spantastic/blob/main/misc/spantastic_demo.gif" width="240" height="420">

To manipulate the text, add decorators inside the text block.\
In the example below, mark the text with multiple decorators/spans.

```kotlin
val span = createOmniSpan {
    "Text with bold, underline, absolute size, foreground, and background decorations" {
        bold()
        underline()
        foreground(Color.WHITE)
        background(Color.BLACK)
        absoluteSize(20)
    }
}
binding.textView.apply {
      movementMethod = LinkMovementMethod.getInstance()
      text = span
}
```

It looks like:

<kbd>
<img src="https://github.com/wellingtoncabral/android-spantastic/blob/main/misc/example_2.png">
</kbd> <br /> <br />

# ReadMoreOptions

> Credits: This is just an updated version of [ReadMoreOptions](https://github.com/devendroid/ReadMoreOption) and applying some of the active pull requests in it. 
> Credits go completely to its creator and the people who has contributed with those pull requests.

![ReadMoreOptions](https://github.com/devendroid/ReadMoreOption/raw/master/assets/rmo-1.0.0.gif)

Convert your TextView in ExpandableTextView with added options ReadMore/ReadLess. [Documentation](https://github.com/leodan11/ReadMoreOptions?tab=readme-ov-file#usage).

# ToastKit

> Credits: This is just an updated version of [Motion Toast](https://github.com/Spikeysanju/MotionToast) and applying some of the active pull requests in it. 
> Credits go completely to its creator and the people who has contributed with those pull requests.

![gif](https://github.com/Spikeysanju/Video_templates/blob/master/Motion%20Toast.gif)

## How to use
```
 ToastKit.createToast(this,
 		"Hurray success 😍"
 		"Upload Completed successfully!",
                ToastKit.Style.SUCCESS,
                ToastKit.Gravity.BOTTOM,
                ToastKit.Duration.NORMAL,
                ResourcesCompat.getFont(this,R.font.helvetica_regular))
                
```

# Toasty

> Credits: This is just an updated version of [Toasty](https://github.com/GrenderG/Toasty) and applying some of the active pull requests in it. 
> Credits go completely to its creator and the people who has contributed with those pull requests.

<img src="https://raw.githubusercontent.com/GrenderG/Toasty/master/art/collage.png">

## How to use
Each method always returns a `Toast` object, so you can customize the Toast much more. **DON'T FORGET THE `show()` METHOD!**

To display an error Toast:

``` java
Toasty.error(yourContext, "This is an error toast.", Toast.LENGTH_SHORT, true).show();
```
To display a success Toast:

``` java
Toasty.success(yourContext, "Success!", Toast.LENGTH_SHORT, true).show();
```