Don't forget to add `implementation "com.github.leodan11.custom-view:layout:$custom_version"` to your build file

# ButtonBarLayout

An extension of LinearLayout that automatically switches to vertical orientation when it can't fit its child views horizontally.

# FadeOutParticleFrameLayout

Is an animation for disappearing views like TextViews

![FadeOutParticle](https://github.com/hoomanmmd/FadeOutParticle/blob/main/preview.gif)

## Usage
-----  
``` xml
<com.github.leodan11.customview.layout.FadeOutParticleFrameLayout
 android:id="@+id/fade_out_particle"
 android:layout_width="wrap_content"
 android:layout_height="wrap_content">
	<TextView 
            android:layout_width="wrap_content"
	    android:layout_height="wrap_content"
	    android:text="Fade out Particle" />
 </com.github.leodan11.customview.layout.FadeOutParticleFrameLayout>  
```

To start animation
```java
fadeOutParticle.startAnimation()
```

Reset to initial state
``` java
fadeOutParticle.reset()
```

# GradientLayout

Customize your design to give it a unique style.

## Types

1. GradientConstraintLayout
2. GradientCoordinatorLayout
3. GradientFrameLayout
4. GradientLinearLayout
5. GradientRelativeLayout

## How to use

+ **In XML:**

```xml
<com.github.leodan11.customview.layout.GradientLinearLayout
                android:layout_width="match_parent"
                android:layout_marginTop="@dimen/dimen_10"
                android:orientation="vertical"
                app:gradient_ui_startColor="?colorPrimary"
                app:gradient_ui_endColor="?colorAccent"
                app:gradient_ui_centerColor="?attr/colorError"
                app:gradient_ui_animate="true"
                android:layout_height="wrap_content">

    ---More views---

</com.github.leodan11.customview.layout.GradientLinearLayout>
```

# GroupBoxLayout

Is a container layout view that has a title label and draws a rounded border over the view

> Credits: The module is taken from [GroupBoxLayout](https://github.com/homayoonahmadi/GroupBoxLayout). Credits go completely to its creator and the people who has contributed with those pull requests.

![Preview 1](https://github.com/homayoonahmadi/GroupBoxLayout/blob/master/images/01.jpg)

## How to use

+ **In XML:**

```xml
<com.github.leodan11.customview.layout.GroupBoxLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="5dp"
    android:layoutDirection="ltr"
    android:padding="30dp"
    app:borderColor="@color/teal_700"
    app:borderCornerRadius="8dp"
    app:borderStrokeWidth="2.2dp"
    app:labelText="Form Title"
    app:labelTextColor="@color/teal_700"
    app:labelTextSize="15dp">

    ---More views---

</com.github.leodan11.customview.layout.GroupBoxLayout>
```

You can also review more information about the implementation [here](https://github.com/homayoonahmadi/GroupBoxLayout?tab=readme-ov-file#how-to-use).

# StatefulMotionLayout

Create amazing interactive animations. It is a subclass of ConstraintLayout that helps to manage motion and widget animation. 

## How to use

+ **In XML:**

```xml
<com.github.leodan11.customview.layout.StatefulMotionLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    ---More views---

</com.github.leodan11.customview.layout.StatefulMotionLayout>
```

# TableLayout

Is a powerful Android library for displaying complex data structures and rendering tabular data composed of rows, columns and cells with multi direction scrolling and zooming.

> Credits: The module is taken from [FixedHeaderTableLayout](https://github.com/Zardozz/FixedHeaderTableLayout). Credits go completely to its creator and the people who has contributed with those pull requests.

<img src="https://raw.githubusercontent.com/Zardozz/FixedHeaderTableLayout/master/art/FixedHeaderTableLayout.gif">

Please check out the [project's wiki](https://github.com/Zardozz/FixedHeaderTableLayout/wiki).

# TicketLayout

An Android Library used to implement TicketLayout in android with normal, rounded and scallop corners.

> Credits: The module is taken from [TicketView](https://github.com/vipulasri/TicketView). Credits go completely to its creator and the people who has contributed with those pull requests.

![showcase](https://github.com/vipulasri/TicketView/blob/master/art/showcase.png)

## Usage
 * In XML Layout ([Attrubutes](https://github.com/vipulasri/TicketView/blob/master/README.md#2-usage)):

``` xml
<com.github.leodan11.customview.layout.TicketLayout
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

# ToggleButtonLayout

Easy creation and management of toggle buttons from the Material Design [spec](https://material.io/guidelines/components/buttons.html#buttons-toggle-buttons).

## Usage
Add the ToggleButtonLayout to your layout:
```xml
<com.github.leodan11.customview.layout.ToggleButtonLayout
    android:id="@+id/toggle_button_layout"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_gravity="center_horizontal"
    android:layout_marginBottom="16dp"
    app:menu="@menu/toggles" />
```
where the toggles menu looks like:
```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">

    <item
        android:id="@+id/toggle_left"
        android:icon="@drawable/ic_format_align_left_black_24dp" />

    <item
        android:id="@+id/toggle_center"
        android:icon="@drawable/ic_format_align_center_black_24dp" />

    <item
        android:id="@+id/toggle_right"
        android:icon="@drawable/ic_format_align_right_black_24dp" />
</menu>
```
You can safely ignore lint warnings about needing a title on each item, unless you want a title to appear on each item.

Later, you can get the selected items via:
```kotlin
val selectedToggles = toggleButtonLayout.selectedToggles()
//do what you need to with these selected toggles
```
And you can listen for when toggles are switched:
```kotlin
toggleButtonLayout.onToggledListener = { toggle, selected ->
    Snackbar.make(root, "Toggle " + toggle.id + " selected state " + selected, Snackbar.LENGTH_LONG)
            .show()
}
```



