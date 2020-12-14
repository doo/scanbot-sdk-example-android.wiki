The Scanbot SDK provides the ability to find and extract content from German **Disability Certificates** (DC / AU-Bescheinigung) forms. 

Following fields can be extracted:

* Checkboxes:
  - Initial Certificate (Erstbescheinigung)
  - Renewed Certificate (Folgebescheinigung)
  - Work Accident (Arbeitsunfall, Arbeitsunfallfolgen, Berufskrankheit)
  - Assigned To Accident Insurance Doctor (dem Durchgangsarzt zugewiesen)
* Date Fields:
  - Incapable Since (arbeitsunfähig seit)
  - Incapable Until (voraussichtlich arbeitsunfähig bis ...)
  - Diagnosed On (festgestellt am)

Try our [DC Scanner Example Apps](https://github.com/doo/scanbot-sdk-example-android/tree/master/classical-components-demo/dc-scanner) or check the following step by step integration instructions.

### Step 1 - Add DC Feature as Dependency
`DCScanner` is available with the SDK Package 4. You have to add the following dependencies for it:

    implementation "io.scanbot:sdk-package-4:$latestVersion"
    implementation "io.scanbot:sdk-barcode-assets:$latestVersion"

It can be used in conjunction with `ScanbotCameraView` or separately. Let's have a look at the example with `ScanbotCameraView`.

### Step 2 - Prepare the OCR language blob file and DC Blobs

The DC Recognizer is based on the OCR Feature of Scanbot SDK. Please check the [[Optical-Character-Recognition]] docs for more details.

In order to use the DC Recognizer you need to prepare the English OCR language file.
Place the `eng.traineddata` file in the assets sub-folder `assets/ocr_blobs/` of your app. 

Then on initialization of the SDK call the `prepareOCRLanguagesBlobs(true)` method. Also the usage of the DC Scanner requires a call to `prepareDcBlobs(true)`:

```
import io.scanbot.sdk.ScanbotSDKInitializer;

new ScanbotSDKInitializer()
      .prepareOCRLanguagesBlobs(true)
      .prepareDcBlobs(true)
      ...
      .initialize(this);
```

### Step 3 - Get `DCScanner` instance from `ScanbotSDK` and attach it to `ScanbotCameraView`

    ScanbotSDK scanbotSDK = new ScanbotSDK(this);
    final DCScanner dcScanner = scanbotSDK.dcScanner();
    DCScannerFrameHandler dcScannerFrameHandler = DCScannerFrameHandler.attach(cameraView, dcScanner);

### Step 4 - Add result handler for `DCScannerFrameHandler`

    //java example
    dcScannerFrameHandler.addResultHandler(new DCScannerFrameHandler.ResultHandler() {
        @Override
        public boolean handle(FrameHandlerResult<? extends DisabilityCertificateRecognizerResultInfo, ? extends SdkLicenseError> result) {
            if (result instanceof FrameHandlerResult.Success) {
                DisabilityCertificateRecognizerResultInfo resultInfo = (DisabilityCertificateRecognizerResultInfo) ((FrameHandlerResult.Success) result).getValue();
                //to do something with result here
            }
            return false;
        }
    });

    //kotlin example
    dcScannerFrameHandler.addResultHandler { result ->
        when (result) {
            is FrameHandlerResult.Success -> {
                // to do something with result here result.value
            }
            is FrameHandlerResult.Failure -> {
                // handle license problem here result.error
            }
        }
        false
    }

`handle` will be triggered every time when `DCScanner` detects document content on the camera preview frame or if license error occurred. If `result.value` is not `null` and `result.value.recognitionSuccessful` flag is `true` that shows DC content was successfully recognised.

As a result you will get `DisabilityCertificateRecognizerResultInfo` object that contains all extracted data:

* `DisabilityCertificateInfoBox` checkboxes with content types, states and confidence values
* List of `DateRecord` objects with recognised dates, date types, recognitionConfidenceValues and validationConfidenceValues

That is it! You can start your app and you should see the camera preview which can scan Disability Certificate document.

