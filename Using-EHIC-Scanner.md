The Scanbot SDK provides the ability to scan and extract content from German-issued European health insurance cards (EHIC), a.k.a. elektronische Gesundheitskarten (eGK).

Following fields are supported:

- `SURNAME`,
- `GIVEN_NAME`,
- `DATE_OF_BIRTH`,
- `PERSONAL_IDENTIFICATION_NUMBER`,
- `INSTITUTION_NUMBER`,
- `INSTITUTION_NAME`,
- `CARD_NUMBER`,
- `CARD_EXPIRATION_DATE`


Try our [EHIC Scanner Example App](https://github.com/doo/scanbot-sdk-example-android/tree/master/classical-components-demo/ehic-scanner) or check the following step by step integration instructions.

### Step 1 - Add EHIC Scanner Feature as Dependency

`HealthInsuranceCardScanner` is available with the SDK Package 3. You have to add the following dependency for it:

```
api "io.scanbot:sdk-package-3:$latestVersion"
```

It can be used in conjunction with `ScanbotCameraView` or separately. Let's have a look at example with `ScanbotCameraView`.


### Step 2 - Prepare the OCR language blobs 
The EHIC Scanner is based on the OCR Feature of Scanbot SDK. Please check the [[Optical Character Recognition]] docs for more details.

In order to use the EHIC Scanner you need to prepare the German and English OCR language files as well as some internal EHIC Recognizer specific blob files. Place the `deu.traineddata` and `eng.traineddata` files in the assets sub-folder `assets/ocr_blobs/` of your app.

Then on initialization of the SDK call the `prepareOCRLanguagesBlobs(true)` method:

```kotlin
import io.scanbot.sdk.ScanbotSDKInitializer

ScanbotSDKInitializer()
      .prepareOCRLanguagesBlobs(true)
      ...
      .initialize(this)
```

### Step 3 - Get `HealthInsuranceCardScanner` instance from `ScanbotSDK` and attach it to `ScanbotCameraView`

```kotlin
val scanbotSDK = new ScanbotSDK(this)
val healthInsuranceCardScanner = scanbotSDK.healthInsuranceCardScanner()
val hicScannerFrameHandler = HealthInsuranceCardScannerFrameHandler.attach(cameraView, healthInsuranceCardScanner)
```

### Step 4 - Add result handler for `HealthInsuranceCardScannerFrameHandler`:
    
```kotlin
hicScannerFrameHandler.addResultHandler(object : HealthInsuranceCardScannerFrameHandler.ResultHandler {
    override fun handle(result: FrameHandlerResult<HealthInsuranceCardRecognitionResult?, SdkLicenseError>): Boolean {
        when (result) {
            is FrameHandlerResult.Success -> {
                val detectionResult = result.value
                if (detectionResult?.status == HealthInsuranceCardDetectionStatus.SUCCESS) {
                    // to do something with result here
                }
            }
            is FrameHandlerResult.Failure -> {

            } // handle license error here
        }

        return false
    }
})
```
`handle` will be triggered every time when `HealthInsuranceCardScanner` detects health insurance card on the camera preview frame or license error has occurred. You will get `List<HealthInsuranceCardField> fields`. It is a list of recognized EHIC fields. 

That is it! You can start your app and you should see the camera preview which can scan European health insurance cards forms.
