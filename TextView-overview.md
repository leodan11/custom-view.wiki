Don't forget to add `implementation "com.github.leodan11.custom-view:textview:$custom_version"` to your build file

# MaterialBadgeTextView

TextView to display a badge with text or numerical content.

## Credits
The badge module is taken from [BadgeTextView](https://github.com/SmartToolFactory/BadgeTextView). Credits go completely to its creator and the people who has contributed with those pull requests.

### Creating the View

```xml
<com.github.leodan11.customview.textview.MaterialBadgeTextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/app_name" />
```

### Attributes

Material badge text view offers several attributes for a deeper view configuration, the following table shows all these options and their default value.

| Name  | Description  | Values  | Default  | Related method(s)  |
|:-:|:-:|:-:|:-:|:-:|
| android:background  | Set the background  | color  | `#FF0000`  | N/A |
| badge_circle_threshold  | Circular or rectangular badge  | integer  | 1  | N/A |
| badge_count  | Quantity in number  | integer  | -1  | setBadgeCount  |
| badge_max_number  | Maximum number, to add the prefix +  | integer  | 99  | N/A |
| badge_round_corner_ratio  | Set round corner ratio  | float  | 0.5f  | N/A |
| badge_padding_horizontal  | Set padding horizontal  | dimension  | 4px its equivalence in dp  | N/A |
| badge_padding_vertical  | Set padding vertical  | dimension  | 4px its equivalence in dp  | N/A |
| badge_border_width  | Set border width  | dimension  | 0dp  | N/A |
| badge_border_color  | Set border color  | color  | `rgb(211, 47, 47)`  | N/A |
| badge_shadow_radius  | Set hadow radius  | dimension  | 0dp  | N/A |
| badge_shadow_offset_x  | Set shadow offset X  | dimension  | 0dp  | N/A |
| badge_shadow_offset_y  | Set shadow offset Y  | dimension  | 1.5px its equivalence in dp  | N/A |
| badge_shadow_color  | Set shadow color  | color  | Color(0x55000000)  | N/A |
| badge_is_debug  | View instance information in logs  | boolean  | false  | N/A |


# MoneyTextView

TextView to display amounts of money in different formats.

## Credits
This is just an updated version of [MoneyTextView](https://github.com/fabiomsr/MoneyTextView) and applying some of the active pull requests in it. Credits go completely to its creator and the people who has contributed with those pull requests.

### Creating the View

```xml
<com.github.leodan11.customview.textview.MoneyTextView
       android:layout_width="wrap_content"
       android:layout_height="wrap_content" />
```

You can apply the values and style directly from the view in xml

```xml
<com.github.leodan11.customview.textview.MoneyTextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerHorizontal="true"
        android:layout_marginTop="32dp"
        app:symbol="$"
        app:symbolGravity="start|top"
        app:symbolTextSize="30sp"
        app:symbolMargin="6dp"
        app:amount="1256.56"
        app:baseTextSize="54sp"
        app:decimalDigitsTextSize="30sp"
        app:decimalMargin="6dp"
        app:includeDecimalSeparator="false"
        app:baseTextColor="#009688" />
```

### Attributes

Money text view offers several attributes for a deeper view configuration, the following table shows all these options and their default value.

|           Name          |                                                             Description                                                             |        Values        |   Default  |
|:-----------------------:|:-----------------------------------------------------------------------------------------------------------------------------------:|:--------------------:|:----------:|
| format                  | String containing a DecimalFormat valid format [DecimalFormat]       | string               | ###,##0.00 |
| amount                  | Amount of money to be displayed                                                                                                                  | float                | 0          |
| baseTextSize            | Text size, if neither of decimalDigitsTextSize or symbolTextSize are specified this attribute will effect the whole text                            | sp                   | 18sp       |
| baseTextColor           | Text size, if neither of decimalTextColor or symbolTextColor are specified this attribute will effect the whole text                                          | color                | #000000    |
| gravity                 | Text relative position inside the view                                                                                      | top,bottom,center... | center     |
| symbol                  | Currency Symbol                                                                                                                     | string               | $          |
| symbolMargin            | Separation between the currency symbol and the amount                                                                                           | dp                   | 2dp        |
| symbolTextSize          | Currency symbol text size                                                                                                       | sp                   | 18sp       |
| symbolGravity           | Currency symbol gravity attribute | start,end,top,bottom | top,start  |
| symbolTextColor         | Currency symbol Color                                                                                                                   | color                | #000000    |
| decimalSeparator        | Decimal part separator character                                                                                                | string               | '          |
| decimalMargin           | Separator between the integer part and the decimal                                                                                 | dp                   | 2dp        |
| decimalDigitsTextSize   | Decimal part text size                                                                                               | sp                   | 18sp       |
| decimalGravity          | Decimal part gravity attribute                                                    | top,bottom           | top        |
| decimalTextColor        | Decimal part color                                                                                                           | color                | #000000    |
| decimalUnderline        | Enables decimal part underlining                                                                                              | boolean              | false      |
| includeDecimalSeparator | Hides/Shows the decimal part separator                                                                                                | boolean              | true       |
| fontPath                | Path to a custom font                                                                                                         | string               | N/A           |
