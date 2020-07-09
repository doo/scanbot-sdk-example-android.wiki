Blur estimator component allows you to detect blurriness of still or live image. The result of estimation is a Float number within [0..1] range, where 0.0 is the most crisp image and 1.0 is the most blurred.

You can check [GitHub example](https://github.com/doo/scanbot-sdk-example-android/tree/master/classical-components-demo/blur-estimator) or just follow the steps below.

### SDK setup

To start using Blur Estimator, first add the dependency for Scanbot SDK:

```groovy
implementation("io.scanbot:sdk-package-4:$project.ext.scanbotSdkVersion")
```

Then, setup SDK initialization as described in [Getting started](Getting-started.md#initialize-sdk) part.

In addition to that, you need to set `ScanbotSDKInitializer` flag for pre-fetching blobs for blur detector:

```
.prepareBlurEstimatorBlobs(true)
```

### Layout setup

For Blur Estimator component adding plain `ScanbotCameraView` to layout is enough:

```xml
   <io.scanbot.sdk.camera.ScanbotCameraView
         android:id="@+id/camera_view"
         android:layout_width="match_parent"
         android:layout_height="match_parent" />
```

### Estimator code setup

First of all, `ScanbotCameraView` needs to be set up:

```kotlin
cameraView = findViewById<ScanbotCameraView>(R.id.camera_view)
cameraView.setCameraOpenCallback(CameraOpenCallback {
    cameraView.postDelayed({
        cameraView.useFlash(false)
        cameraView.continuousFocus()
    }, 700)
})

    ...
        
override fun onResume() {
    super.onResume()
    cameraView.onResume()
}

override fun onPause() {
    super.onPause()
    cameraView.onPause()
}
```

Next, set up estimator, create `FrameHandler` and attach it to `ScanbotCameraView`:

```kotlin
val blurEstimator = ScanbotSDK(this).blurEstimator()
resultCaption = findViewById<TextView>(R.id.blur_estimated_result)

	...

val blurFrameHandler = object : FrameHandler {
    @Synchronized
    override fun handleFrame(previewFrame: FrameHandler.Frame): Boolean {
        if (isEnabled.get()) {
            val blurValue = blurEstimator.estimate(
                previewFrame.frame, previewFrame.width, previewFrame.height,
                previewFrame.frameOrientation)

            runOnUiThread {
                resultCaption.text = String.format("Image blurriness: %.2f", blurValue)
            }
        }

        return false
    }
}

	...	
	
cameraView.addFrameHandler(blurFrameHandler)
```

Now the live frames will be processed inside `FrameHandler`, passed to `blurEstimator` and resulting blurriness value will be displayed in a `TextView`.

### Estimating blur of a still image

Alternatively to live detection, you can run estimator on an image that has just been captured or the one that you've retrieved from gallery:

```kotlin
override fun onPictureTaken(image: ByteArray, imageOrientation: Int) {
    val bitmap = BitmapFactory.decodeByteArray(image, 0, image.size)
    blurEstimator.estimateInBitmap(bitmap, imageOrientation)
}
```