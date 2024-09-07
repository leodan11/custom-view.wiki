Don't forget to add `implementation "com.github.leodan11.custom-view:ticketview:$custom_version"` to your build file

# TicketLayout

An Android Library used to implement TicketLayout in android with normal, rounded and scallop corners.

## Credits
The module is taken from [TicketView](https://github.com/vipulasri/TicketView). Credits go completely to its creator and the people who has contributed with those pull requests.


# TicketView

An Android Library used to implement TicketView in android with normal, rounded and scallop corners.

## Credits
The module is taken from [TicketView](https://github.com/vipulasri/TicketView). Credits go completely to its creator and the people who has contributed with those pull requests.

### Creating the View

``` xml
<com.github.leodan11.customview.ticketview.TicketView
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