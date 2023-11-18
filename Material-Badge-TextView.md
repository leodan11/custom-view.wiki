A custom Android TextView to display a badge.

# Creating the View

```xml
<com.leodan11.textview.MaterialBadgeTextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/app_name" />
```

# Attributes

Material badge text view offers several attributes for a deeper view configuration, the following table shows all these options and their default value.

| Name  | Description  | Values  | Default  | Related method(s)  |
|---|---|---|---|---|
| android:background  | Set the background  | color  | `#FF0000`  |   |
| badge_circle_threshold  | Circular or rectangular badge  | integer  | 1  |   |
| badge_count  | Quantity in number  | integer  | -1  | setBadgeCount  |
| badge_max_number  | Maximum number, to add the prefix +  | integer  | 99  |   |
| badge_round_corner_ratio  | Set round corner ratio  | float  | 0.5f  |   |
| badge_padding_horizontal  | Set padding horizontal  | dimension  | 4px its equivalence in dp  |   |
| badge_padding_vertical  | Set padding vertical  | dimension  | 4px its equivalence in dp  |   |
| badge_border_width  | Set border width  | dimension  | 0dp  |   |
| badge_border_color  | Set border color  | color  | `rgb(211, 47, 47)`  |   |
| badge_shadow_radius  | Set hadow radius  | dimension  | 0dp  |   |
| badge_shadow_offset_x  | Set shadow offset X  | dimension  | 0dp  |   |
| badge_shadow_offset_y  | Set shadow offset Y  | dimension  | 1.5px its equivalence in dp  |   |
| badge_shadow_color  | Set shadow color  | color  | Color(0x55000000)  |   |
| badge_is_debug  | View instance information in logs  | boolean  | false  |   |