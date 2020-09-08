The Scanbot SDK provides the ability to perform text recognition directly on the Camera frames.
As a result of scanning, the user gets the `GenericTextRecognitionResult` class instance, which contains the raw text extracted from the frame and symbol boxes.

Try our [Data Scanner SDK App](https://github.com/doo/scanbot-sdk-example-android/tree/master/classical-components-demo/generic-text-recognizer) or check the following step by step integration instructions.

### Step 1 - Add Data Scanner SDK as a Dependency

`Data Scanner SDK` is available with the SDK Package 4. You have to add the following dependencies for it:

```
api "io.scanbot:sdk-package-4:$latestSdkVersion"
api "io.scanbot:sdk-generictext-assets:$latestSdkVersion"
```

It can be conveniently used in conjunction with `ScanbotCameraView` (e.g. live detection for preview).

### Step 2 - Add desired blobs prefetching to SDK config

Add OCR training data file (.traineddata) for the desired language to the `assets`. See [Optical Character Recognition](https://github.com/doo/scanbot-sdk-example-android/wiki/Optical-Character-Recognition).

Add calls for `.prepareOCRLanguagesBlobs(true)` and `.prepareGenericTextRecognizerBlobs(true)` methods for ScanbotSDKInitializer.

```kotlin
    override fun onCreate() {
        super.onCreate()

        ScanbotSDKInitializer()
                .license(this, licenseKey)
                // TODO: other configuration calls
                .prepareOCRLanguagesBlobs(true)
                .prepareGenericTextRecognizerBlobs(true)
                .initialize(this)
    }
```

### Step 3 - Add `ScanbotCameraView` to layout

```xml
<io.scanbot.sdk.camera.ScanbotCameraView
        android:id="@+id/camera_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
```

### Step 4 - get `GenericTextRecognizer` instance from `ScanbotSDK` and attach it to `ScanbotCameraView`

```kotlin
val scanbotSdk = ScanbotSDK(this)
val textRecognizer = scanbotSdk.genericTextRecognizer()
val textRecognizerFrameHandler = GenericTextRecognizerFrameHandler.attach(cameraView, textRecognizer)
```

### Step 5 - Set up the needed config for the Generic Text Recognizer instance

```kotlin
// will pass all the strings in the format "0123 123456"
textRecognizer.setValidator("#### ######")
```

### Step 6 - Add result handler for `GenericTextRecognizerFrameHandler`

```kotlin
textRecognizerFrameHandler.addResultHandler(object : GenericTextRecognizerFrameHandler.ResultHandler {
    override fun handle(result: FrameHandlerResult<GenericTextRecognitionResult, SdkLicenseError>): Boolean {
           if (result is FrameHandlerResult.Success && result.value.validationSuccessful) {
               proceedToResult(result.value.rawText)
               return true
           }
           return false
       }
    }
})
```

### Step 7 - Improve the quality and performance of the recognition by setting a custom cleaner and validation callbacks and changing options

```kotlin
// CUSTOM VALIDATION FUNCTION in addition to a pattern:
genericTextScanner.setValidator("######", object : GenericTextRecognizer.GenericTextValidationCallback {
           override fun validate(text: String): Boolean {
               return text.first() in listOf('1', '2') // TODO: add additional validation for the recognized text
           }
       })

// CUSTOM CLEANER FUNCTION.
// If the string which is needed to scan is not clearly separated from other parts of the text
// then enable this setting. This will only work with 'pattern' variable from the validator:
genericTextScanner.matchSubstringForPattern = true

// As an alternative it is possible to extract the valuable text from the raw scanned text manually
// using a Cleaner. The effective implementation of this function might significantly improve the speed
// of scanning
genericTextScanner.setCleaner(object : GenericTextRecognizer.CleanRecognitionResultCallback {
    override fun process(rawText: String): String {
        return extractValuableDataFromText(rawText)
    }
})

// Set needed supported languages (it is required to add needed blobs to assets)
genericTextScanner.supportedLanguages = setOf(Language.ENG, Language.DEU)

// Set which symbols are supported by recognizer
genericTextScanner.allowedSymbols = setOf('a', 'b', 'c')

// Those parameters allow to customize the performance and quality of recognition. The default values mean that
// that to return a result from the recognizer it is required that 2 of 3 latest scanned frames contain
// the same reconized result
genericTextScanner.minimumNumberOfRequiredFramesWithEqualRecognitionResult // (default is 2)
genericTextScanner.maximumNumberOfAccumulatedFrames // (default is 3)

```