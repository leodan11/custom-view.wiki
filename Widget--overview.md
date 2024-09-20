Don't forget to add `implementation "com.github.leodan11.custom-view:widget:$custom_version"` to your build file

# ExpandableCardView

Simple expandable CardView for Android.

## Credits
The module is taken from [ExpandableCardView](https://github.com/AleSpero/ExpandableCardView). Credits go completely to its creator and the people who has contributed with those pull requests. [More details](https://github.com/AleSpero/ExpandableCardView?tab=readme-ov-file#declaring-the-view).

### Creating the View

``` xml
<com.github.leodan11.customview.widget.ExpandableCardView
            android:id="@+id/expandable_cardview"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="10dp"
            app:expandIcon="@drawable/baseline_add"
            app:expandOnClick="true"
            app:expandTitle="@string/text_value_read_more"
            app:innerViewExpand="@layout/example_content" />
```

### Attributes

ExpandableCardView offers several attributes for a deeper view configuration, the following table shows all these options and their default value.

| Name  | Description  | Values  | Default  | Related method(s)  |
|:-:|:-:|:-:|:-:|:-:|
| expandTitle  | Set the title | `String` or `integer` | N/A  | `setTitle()` |
| expandIcon  | Set the icon to the beginning of the title  | `drawable` or `DrawableRes` | N/A  | `setIcon()` |
| expandIconTint  | Set `expandIcon` tint | `ColorInt` | N/A  | `setIconTint()` or `setIconTintRes()` |
| expandArrowIcon  | Set icon displayed to expand card | `drawable` or `DrawableRes` | `R.drawable.baseline_keyboard_arrow_down`  | `setIconArrow()` |
| expandArrowIconTint  | Set `expandArrowIcon` tint  | `ColorInt` | N/A  | `setIconArrowTint()` or `setIconArrowTintRes()` |
| innerViewExpand  | View to be displayed when expanding the card | `reference` | N/A  | N/A |
| expandOnClick  | Enable the expand option | `boolean` | `false`  | N/A |
| animationExpandDuration  | Animation time | `integer` | `350`  | N/A |
| startExpanded  | Start expanded or not | `boolean` | `false`  | N/A |

If you want to add more functionality, you can use the following methods to capture the actions.

* `setOnExpandedListener` Allows you to listen to the current status..
* `removeOnExpandedListener` Remove current listener.


# SignatureView

Is an open source Android library which allow developers to produce pen and paper like effect for creating signatures on Android. [More details](https://github.com/leodan11/SignatureView?tab=readme-ov-file#attributes).

### Creating the View

``` xml
<com.github.leodan11.customview.widget.SignatureView
    android:id="@+id/signature_view"
    android:layout_width="match_parent"
    android:layout_height="wrap_content" />
```


# Speed Dial

Android library providing an implementation of the [Material Design Floating Action Button Speed Dial](https://material.io/guidelines/components/buttons-floating-action-button.html#buttons-floating-action-button-transitions) for both classic View.

## Credits
The module is taken from [FloatingActionButtonSpeedDial](https://github.com/leinardi/FloatingActionButtonSpeedDial). Credits go completely to its creator and the people who has contributed with those pull requests. [More details](https://github.com/leinardi/FloatingActionButtonSpeedDial?tab=readme-ov-file#basic-use-for-classic-view).

### Creating the View

``` xml
<com.github.leodan11.customview.widget.speeddial.SpeedDialView
            android:id="@+id/speedDial"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="16dp"
            android:layout_gravity="bottom|end"
            app:sdMainFabClosedSrc="@drawable/baseline_add" />
```

# SnowfallView

Implementation of Snowfall View on Android. [More details](https://github.com/leodan11/AndroidSnowfall?tab=readme-ov-file#snowfallview-attributes).

### Creating the View

``` xml
<com.github.leodan11.customview.widget.SnowfallView
      android:layout_width="match_parent"
      android:layout_height="match_parent" />
```

# TicketView

An Android Library used to implement TicketView in android with normal, rounded and scallop corners.

## Credits
The module is taken from [TicketView](https://github.com/vipulasri/TicketView). Credits go completely to its creator and the people who has contributed with those pull requests.

### Creating the View

``` xml
<com.github.leodan11.customview.widget.TicketView
        android:layout_width="match_parent"
        android:layout_height="160dp"
        android:layout_marginTop="60dp"
        android:layout_marginLeft="20dp"
        android:layout_marginRight="20dp"
        android:id="@+id/ticketView"
        app:ticketOrientation="vertical"
        app:ticketScallopRadius="10dp"
        app:ticketShowBorder="false"
        app:ticketScallopPositionPercent="50"
        app:ticketShowDivider="true"
        app:ticketDividerType="dash"
        app:ticketDividerPadding="0dp"
        app:ticketElevation="14dp"/>
```