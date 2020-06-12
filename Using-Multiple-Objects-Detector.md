The Scanbot SDK provides the ability to detect multiple non-overlapping rectangular objects (like a bunch of business cards) with a single snap.
As a result of detection, the user gets a list of `Polygon` instances, each representing coordinates of a detected object.

Additionally, `MultipleObjectsDetector.Params` can be used to filter results by aspect ratio for detected objects. See [Detection params](#detection-params)

Try our [Multiple Objects Detector Example App](https://github.com/doo/scanbot-sdk-example-android/tree/master/classical-components-demo/multiple-objects-detector) or check the following step by step integration instructions.

### Step 1 - Add Multiple Objects Detector Feature as a Dependency

`MultipleObjectsDetector` is available with the SDK Package 4. You have to add the following dependency for it:

```
api "io.scanbot:sdk-package-4:$latestVersion"
```

It can be used both in conjunction with `ScanbotCameraView` (live detection, e.g. for preview) and by itself for detection on a Bitmap.


### Step 2 - Add `ScanbotCameraView` and `MultiplePolygonsView` to layout

```xml
<io.scanbot.sdk.camera.ScanbotCameraView
        android:id="@+id/camera_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        >

    <io.scanbot.sdk.ui.multipleobjects.MultiplePolygonsView
            android:id="@+id/polygon_view"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            app:polygonFillColor="#55009688"
            app:polygonStrokeColor="#ff80cbc4"
            app:polygonStrokeWidth="8dp"
            />
</io.scanbot.sdk.camera.ScanbotCameraView>
```

### Step 3 - get `MultipleObjectsDetector` instance from `ScanbotSDK` and attach it to `ScanbotCameraView`

```kotlin
val scanbotSdk = ScanbotSDK(this)
val multipleObjectsDetector = scanbotSdk.multipleObjectsDetector()
val multipleObjectsFrameHandler = MultipleObjectsFrameHandler.attach(cameraView, multipleObjectsDetector)
```

### Step 4 - Add result handler for `MultipleObjectsFrameHandler`:

```kotlin
multipleObjectsFrameHandler.addResultHandler(polygonView.multipleObjectDetectorHandler)
```

### Step 5 - Feed snapped picture to `MultipleObjectsDetector`, process results

First, decode image `ByteArray`, obtained from camera's callback, taking into account image orientation:
```kotlin
override fun onPictureTaken(image: ByteArray, imageOrientation: Int) {
    val bitmap = BitmapFactory.decodeByteArray(image, 0, image.size)
    val matrix = Matrix().apply {
        setRotate(imageOrientation.toFloat(), bitmap.width / 2f, bitmap.height / 2f)
    }
    val resultBitmap = Bitmap.createBitmap(bitmap, 0, 0, bitmap.width, bitmap.height, matrix, false)
}
```

Alternatively, `ImageProcessor` can be used for utilizing image orientation:
```kotlin
val resultBitmap = imageProcessor.process(bitmap, listOf(RotateOperation(imageOrientation)))
```

Next, we can get detected polygons from `MultipleObjectDetector`:
```kotlin
val polygons = multipleObjectsDetector.detectOnBitmap(resultBitmap)
```

As an example of further application, we can use given polygons to crop detected objects as separate pages:
```kotlin
val pageProcessor = scanbotSDK.pageProcessor()
val pageFileStorage = scanbotSDK.pageFileStorage()

val detectedObjectsPages: List<Page> = polygons.map { polygon ->
    val pageId = pageFileStorage.add(resultBitmap)
    val page = Page(pageId, Collections.emptyList(), DetectionResult.OK, ImageFilterType.NONE)
    pageProcessor.cropAndRotate(page, 0, polygon.polygonF)
}
```

### Detection params

`MultipleObjectsDetector` allows customization using `MultipleObjectsDetector.Params` class, instance of which should be set via `MultipleObjectsDetector.setParams` method.
It accepts two values - `minAspectRatio` and `maxAspectRatio`, which together represent range. `MultipleObjectsDetector` will qualify only objects within that range and ignore all others.
```kotlin
multipleObjectsDetector.setParams(MultipleObjectsDetector.Params(1.6f, 1.8f))
```

The aspect ratio is calculated as `width/height`. This means that we can distinguish between different desired orientations: aspect ratio in a range from 1 (square) to 2 (one side is two times bigger from the other) qualifies landscape-oriented objects, whereas ratio 0,5 .. 1 - portrait-oriented.

This all can be explained using real-life example. One of business card size standards is 8,9cm X 5,1cm (3.5" x 2"), which makes landscape-aligned card to have 8,9 / 5,1 = 1,745 aspect ratio, and portrait-aligned cards - 5,1 / 8,9 = 0,573.
Setting `minAspectRatio` and `maxAspectRatio` to 1,6 and 1,9 respectively will allow to detect horizontally-aligned business cards. Using range 0,4 .. 0,7 is for vertically aligned cards, and 0,4 .. 1,9 will allow both and all in-between.

That is it! You can start your app and you should see the camera preview which detects multiple objects on-the-fly.
