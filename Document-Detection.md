[`ContourDetector`](https://scanbotsdk.github.io/documentation/android/api/net.doo.snap/net/doo/snap/lib/detector/ContourDetector.html) is used for performing document detection and applying the image filters.

## Document Detection

The Document Detection of Scanbot SDK is based on edge detection. To detect the edges and get the boundaries of a document sheet on a still image use the `detect(image)` method of `ContourDetector`:

```kotlin
    val detector = ScanbotSDK(context).contourDetector()
    val result = detector.detect(origininalBitmap)  // pass a Bitmap or the image data as byte[]
    val polygon = detector.getPolygonF()
```

Here we are detecting the boundaries and receiving a [`DetectionResult`](https://scanbotsdk.github.io/documentation/android/api/net.doo.snap/net/doo/snap/lib/detector/DetectionResult.html). It is an enum which represents the recognition status.

Regardless of the `DetectionResult`, you can acquire the detected boundaries as a polygon using the `detector.getPolygonF()` method. If the polygon was not detected, it will return an empty `List`. On success you will get a `List` with 4 points (one for each corner - top_left, top_right, bottom_right, bottom_left). Each point has coordinates in a range between `[0..1]`, representing position relative to the image size. For instance, if a point has the coordinates (0.5, 0.5), it means that it is located exactly in the center of the image.

### Types of Document Detection algorithms
User can select which technology of the document detection will be used. There are two options: Edge-based and ML-based. The Edge based technology detects all the edges on the picture and then predicts which of those edges may form the document.
The ML-based approach finds a document using computer-vision technologies. It might be much faster for Live-detection than the Edge-based approach.

The ML-base approach also requires an additional Gradle dependency.
```groovy
implementation "io.scanbot:sdk-ml-docdetector:$scanbotSdkVersion"
```

To select the type of the Document Detection technology, use the following snippet during the SDK-initialization. The Edge-based approach will be used by default.

```kotlin
import io.scanbot.sdk.ScanbotSDKInitializer

class ExampleApplication : Application() {

    override fun onCreate() {
        super.onCreate()

        // Initialize the Scanbot Scanner SDK:
        ScanbotSDKInitializer()
             .contourDetectorType(ContourDetector.Type.ML_BASED) // EDGE_BASED is Default
             .initialize(this)
    }
}
```

Then, to get an instance of a ContourDetector, use `ScanbotSDK` object. It will create a NEW contour detector for each call.


```kotlin
import io.scanbot.sdk.ScanbotSDKInitializer
    val detector = ScanbotSDK(context).contourDetector()
```

Warning! `ContourDetector()` constructor was marked as deprecated. It will create an instance of the document detector with Edge-based technology under the hood and ignore the setting passed to `ScanbotSDKInitializer`
