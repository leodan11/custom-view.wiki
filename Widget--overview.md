Don't forget to add `implementation "com.github.leodan11.custom-view:widget:$custom_version"` to your build file

# SignatureView

Is an open source Android library which allow developers to produce pen and paper like effect for creating signatures on Android. [More details](https://github.com/leodan11/SignatureView?tab=readme-ov-file#attributes).

### Creating the View

``` xml
<com.github.leodan11.customview.widget.SignatureView
    android:id="@+id/signature_view"
    android:layout_width="match_parent"
    android:layout_height="wrap_content" />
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