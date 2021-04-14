To improve both the end user's experience and scanning quality you can add visual guidance to the scanning UI.

This will help the user understand the desired positioning, orientation, and size of the scanned document in the camera preview and take care of preliminary processing to better the results.

### General idea

Put your future finder view on top of `ScanbotCameraView` in the same parent, set its `id` to `ScanbotCameraView` using `app:finder_view_id="@id/my_finder_view"` attribute.

Note the following limitations though:

* the parent view should not have any padding. `ScanbotCameraView` should have `android:layout_width="match_parent"` and `android:layout_height="match_parent"` layout parameters and no padding or margins;
* the "Finder Overlay" view can have any margins, size, background or even child views, but it should always be **over the camera preview frame**, otherwise it will throw an `IllegalStateException`.

Not only will this direct the user's scanning process but also the `FrameHandler`, attached to given `ScanbotCameraView` will receive a non-null `FrameHandler.Frame.finderRect` object that will represent the frame area within the view finder's bounds. That can later be used, for example, for other SDK components that accept finder rect.

### Option 1: bare `android.view.View` (full customization)

In case you want full control over the look and feel of the view finder - you can use any `android.view.View` subclass as a finder view. Take this example:

```xml
    <io.scanbot.sdk.camera.ScanbotCameraView
        android:id="@+id/camera_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:finder_view_id="@id/my_finder_view" />

    <View
        android:id="@+id/my_finder_view"
        android:layout_width="match_parent"
        android:layout_height="100dp"
        android:layout_gravity="bottom"
        android:layout_marginLeft="20dp"
        android:layout_marginRight="20dp"
        android:layout_marginBottom="200dp"
        android:background="@drawable/finder_view_container_bg" />
```

where `@drawable/finder_view_container_bg` is an `xml`-drawable with bounds outline. The result might look like [this](images/visual-snap-guidance_finder_view_outline.jpg).

### Option 2: `FinderOverlayView` - ready-to-use solution

Instead of plain `android.view.View` you can use our specially made `FinderOverlayView` class. It handles all the hassle and leaves you with just a little bit of styling. Take this example:

```xml
    <io.scanbot.sdk.camera.ScanbotCameraView
            android:id="@+id/camera_view"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            app:finder_view_id="@id/my_finder_view" />

    <io.scanbot.sdk.ui.camera.FinderOverlayView
            android:id="@+id/my_finder_view"
            android:layout_width="match_parent"
            android:layout_height="match_parent" />
```

This component allows the following customizations:

* `overlay_color` - color of area outside finder view gap
* `overlay_stroke_color` - color of finder view border
* `stroke_width` - width of finder view border
* `corner_radius` - radius for rounded corners of finder view border
* `min_padding` - minimum space between the finder view and screen borders
* `fixed_width` - finder view's fixed width
* `fixed_height` - finder view's fixed height

Alternatively, if you do not want to specify a fixed width and height, you can programmatically set the desired finder view aspect ratio. It will then take all the available screen space, respecting given aspect ratio and padding:

```kotlin
    val requiredPageAspectRatios = listOf(FinderAspectRatio(85.60, 53.98)) // ~credit card size

    ...

    val finderOverlayView = findViewById<FinderOverlayView>(R.id.finder_overlay_view)
    finderOverlayView.setRequiredAspectRatios(requiredPageAspectRatios)
```

The result might look like [this](images/visual-snap-guidance_finder_view_rtu.jpg).

### `AdaptiveFinderOverlayView` - for range of desired aspect ratios

In case you are scanning different documents with different acceptable aspect ratios, but still want to preserve the logic of having a pre-selected rectangle of the document - you might use `AdaptiveFinderOverlayView`.

Take this example:

```xml
    <io.scanbot.sdk.camera.ScanbotCameraView
            android:id="@+id/camera_view"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            app:finder_view_id="@id/my_finder_view" />

    <io.scanbot.sdk.ui.camera.AdaptiveFinderOverlayView
            android:id="@+id/my_finder_view"
            android:layout_width="match_parent"
            android:layout_height="match_parent" />
```

`AdaptiveFinderOverlayView` uses `ContourDetectorFrameHandler` in its logic, so we also need to set that up:

```kotlin
// we can use several aspect ratios here:
val pageAspectRatios = listOf( // this is for ContourDetectorFrameHandler
        PageAspectRatio(21.0, 29.7), // a4 sheet size
        PageAspectRatio(85.60, 53.98)) // credit card size
val finderAspectRatios = pageAspectRatios.toFinderAspectRatios() // for AdaptiveFinderOverlayView

val cameraView = findViewById<ScanbotCameraView>(R.id.camera_view)
val finderOverlayView = findViewById<AdaptiveFinderOverlayView>(R.id.my_finder_view)

finderOverlayView.setRequiredAspectRatios(finderAspectRatios)

val contourDetectorFrameHandler = ContourDetectorFrameHandler.attach(cameraView, scanbotSDK.contourDetector())
contourDetectorFrameHandler.setRequiredAspectRatios(pageAspectRatios)
contourDetectorFrameHandler.addResultHandler(finderOverlayView.contourDetectorFrameHandler)
```

Now during live detection the finder view will adjust its borders to a detected document if it is within range of the aspect ratios set.
