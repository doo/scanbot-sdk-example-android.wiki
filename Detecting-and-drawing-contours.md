After you have set up the `ScanbotCameraView` the next logical step would be to start using contour detection and draw the results on the screen.

#### Some background

`ScanbotCameraView` has a method `getPreviewBuffer()` which allows you to register for preview frames from the camera. While you can implement your own smart features, the Scanbot SDK comes with built-in `ContourDetectorFrameHandler` which performs contour detection and the outputs results to listeners.

#### Contour detection

To start contour detection, you have to attach the `ContourDetectorFrameHandler` to the preview buffer:

```java
    ContourDetector detector = new ScanbotSDK(context).contourDetector();
    ScanbotCameraView cameraView = (ScanbotCameraView) findViewById(R.id.cameraView);

    ContourDetectorFrameHandler frameHandler = new ContourDetectorFrameHandler((Context) this, detector);
    cameraView.getPreviewBuffer().addFrameHandler(frameHandler);
```
or even shorter
```java
    ContourDetector detector = new ScanbotSDK(context).contourDetector();
    ContourDetectorFrameHandler frameHandler = ContourDetectorFrameHandler.attach(cameraView, detector);
```

At his point, the contour detection becomes active. Now all we have to do is wait for the results:

```java
    // Java example
    frameHandler.addResultHandler(new ContourDetectorFrameHandler.ResultHandler() {

        @Override
        public boolean handle(@NotNull FrameHandlerResult<? extends ContourDetectorFrameHandler.DetectedFrame, ? extends SdkLicenseError> result) {
            if (result instanceof FrameHandlerResult.Success) {
                final ContourDetectorFrameHandler.DetectedFrame detectedFrame = (ContourDetectorFrameHandler.DetectedFrame) ((FrameHandlerResult.Success) result).getValue();
                //handle result here
            } else {
                //there a license probleh here so you need to handle it
            }
          
            return false
        }
    });
```

```kotlin
    //Kotlin example 
    frameHandler.addResultHandler(ContourDetectorFrameHandler.ResultHandler { result ->
        when (result) {
            is FrameHandlerResult.Success -> {
                // to do something with result here result.value.detectionResult
                
            }
            is FrameHandlerResult.Failure -> {  
                //there a license probleh here so you need to handle it
			  }
        }
        false
    })
```
#### Contour detection parameters

You can easily control the contour detection sensitivity by modifying the optional parameters in `ContourDetectorFrameHandler`:
```java
    ContourDetector detector = new ScanbotSDK(context).contourDetector();
    ContourDetectorFrameHandler frameHandler = ContourDetectorFrameHandler.attach(cameraView, detector);
    frameHandler.setAcceptedAngleScore(75);
    frameHandler.setAcceptedSizeScore(80);
```

`setAcceptedAngleScore(Double acceptedAngleScore)` - set the minimum score in percent (0 - 100) of the perspective distortion to accept a detected document. The default value is 75.0. You can set lower values to accept more perspective distortion.

Warning: Lower values result document images which are blurred more.

`setAcceptedSizeScore(Double acceptedSizeScore)` - set the minimum size in percent (0 - 100) of the screen size to accept a detected document. It is sufficient that either the height or the width match the score. The default value is 80.0.

Warning: Lower values result in low resolution document images.

#### Drawing detected contour

To draw the detected contour use `PolygonView`. First, add it as a sub-view of `ScanbotCameraView`:

```xml
    <io.scanbot.sdk.camera.ScanbotCameraView
        android:id="@+id/cameraView"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <io.scanbot.sdk.ui.PolygonView
            android:id="@+id/polygonView"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            app:polygonStrokeWidth="8dp"
            app:polygonStrokeColor="#ffffff"
            app:polygonFillColor="#00ff00"/>

    </io.scanbot.sdk.camera.ScanbotCameraView>
```

Second, `PolygonView` should receive callbacks from `ContourDetectorFrameHandler`:

```java
    PolygonView polygonView = (PolygonView) findViewById(R.id.polygonView);
    frameHandler.addResultHandler(polygonView.contourDetectorResultHandler);
```

Done. If you are starting the app, the polygon will be drawn on the screen.

#### Customizing drawn polygon

`PolygonView` supports the following attributes (which you can add in XML, as shown in the example above):

* `polygonStrokeWidth` - width (thickness) of polygon lines
* `polygonStrokeColor` - color of polygon lines
* `polygonFillColor` - fill color of polygon
* `polygonStrokeColorOK` - color of polygon lines when detection is successful (optional)
* `polygonFillColorOK` - fill color of polygon when detection is successful (optional)
