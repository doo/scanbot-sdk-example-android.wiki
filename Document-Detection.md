[`ContourDetector`](https://scanbotsdk.github.io/documentation/android/api/net.doo.snap/net/doo/snap/lib/detector/ContourDetector.html) is used for performing document detection and applying the image filters.

## Document Detection

The Document Detection of Scanbot SDK is based on edge detection. To detect the edges and get the boundaries of a document sheet on a still image use the `detect(image)` method of `ContourDetector`:

    ContourDetector detector = new ContourDetector();
    DetectionResult result = detector.detect(origininalBitmap);  // pass a Bitmap or the image data as byte[]
    List<PointF> polygon = detector.getPolygonF();

Here we are detecting the boundaries and receiving a [`DetectionResult`](https://scanbotsdk.github.io/documentation/android/api/net.doo.snap/net/doo/snap/lib/detector/DetectionResult.html). It is an enum which represents the recognition status.

Regardless of the `DetectionResult`, you can acquire the detected boundaries as a polygon using the `detector.getPolygonF()` method. If the polygon was not detected, it will return an empty `List`. On success you will get a `List` with 4 points (one for each corner - top_left, top_right, bottom_right, bottom_left). Each point has coordinates in a range between [0..1], representing position relative to the image size. For instance, if a point has the coordinates (0.5, 0.5), it means that it is located exactly in the center of the image.

