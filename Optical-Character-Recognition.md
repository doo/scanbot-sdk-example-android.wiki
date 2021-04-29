Scanbot SDK for Android provides a simple and convenient API ([`OpticalCharacterRecognizer`](https://scanbotsdk.github.io/documentation/android/api/io/scanbot/sdk/ocr/OpticalCharacterRecognizer.html)) to run Optical Character Recognition (OCR) on images.
As result you get:

- a searchable PDF document with the recognized text layer (aka. sandwiched PDF document);
- recognized text as plain text;
- bounding boxes of all recognized paragraphs, lines and words;
- text results and confidence values for each bounding box.

The Scanbot OCR feature is based on the Tesseract OCR engine with some modifications and enhancements.
The OCR engine supports a wide variety of languages. For each desired language a corresponding OCR training data file (`.traineddata`) must be provided.
Furthermore, the special data file `osd.traineddata` is required (used for orientation and script detection).
The Scanbot SDK package contains no language data files so as to keep the SDK small in size. You have to download and include the desired language files in your app.

## Preconditions to achieve a good OCR result

### Conditions while scanning
A perfect document for OCR is flat, straight, in the highest possible resolution and does not contain large shadows, folds, or any other objects that could distract the recognizer. Our UI and algorithms do their best to help you meet these requirements. But as in photography, you can never fully get the image information back that was lost during the shot.

### Languages
You can use multiple languages for OCR. But since the recognition of characters and words is a very complicated process, increasing the number of languages lowers the overall precision. With more languages, there are more results that the detected word could match. We suggest using as few languages as possible. Make sure that the language you are trying to detect is supported by the SDK and added to the project.

### Size and position
Put the document on a flat surface. Take the photo from straight above in parallel to the document to make sure that the perspective correction does not need to be applied much. The document should fill as much of the camera frame while still showing all of the text that needs to be recognized. This results in more pixels for each character that needs to be detected and hence, more detail. Skewed pages decrease the recognition quality.

### Light and shadows
More ambient light is always better. The camera takes the shot at a lower ISO value, which results in less grainy photos. You should make sure that there are no visible shadows. If you have large shadows, it is better to take the shot at an angle instead. We also do not recommend using the flashlight - from this low distance it creates a light spot at the center of the document which decreases the recognition quality.

### Focus
The document needs to be properly focused so that the characters are sharp and clear. The auto-focus of the camera works well if you meet the minimum required distance for the lens to be able to focus. This usually starts at 5-10cm.

### Typefaces
The OCR trained data is optimized for common serif and sans-serif font types. Decorative or script fonts drastically decrease the quality of the recognition.


## Implementing OCR

## Step 1 - Add OCR Feature as Dependency
The OCR feature is provided in **Scanbot SDK Package II**. You have to add the corresponding dependency for Package II `io.scanbot:sdk-package-2` or higher in your `build.gradle`:

```groovy
implementation "io.scanbot:sdk-package-2:$scanbotSdkVersion"
```

Get the latest `$scanbotSdkVersion` from [[Release History]].


## Step 2 - Download and Provide OCR Language Files
You can find a list of all supported OCR languages and download links on this [Tesseract site page](https://tesseract-ocr.github.io/tessdoc/Data-Files).

⚠️ Please choose and download the proper version of the language data files:

- For the latest version of Scanbot SDK **1.50.0 or newer** - [LSTM Data Files for Version **4.00**](https://tesseract-ocr.github.io/tessdoc/Data-Files#data-files-for-version-400-november-29-2016).
- For the older versions of Scanbot SDK **<= 1.41.0** - [Data Files for Version **3.04/3.05**](https://tesseract-ocr.github.io/tessdoc/Data-Files#data-files-for-version-304305).

Download the files and place them in the assets sub-folder `assets/ocr_blobs/` of your app.

Example:

- `assets/ocr_blobs/osd.traineddata` // required special data file
- `assets/ocr_blobs/eng.traineddata` // english language file
- `assets/ocr_blobs/deu.traineddata` // german language file


## Step 3 - Initialization
In order to initialize the Scanbot SDK with provided OCR data files, you have to call `prepareOCRLanguagesBlobs(true)` on initialization of the SDK.
In your `Application` class:

```kotlin
import io.scanbot.sdk.ScanbotSDKInitializer

	...
	
    ScanbotSDKInitializer()
        .prepareOCRLanguagesBlobs(true)
        ...
        .initialize(this)
```

Then get an instance of the `OpticalCharacterRecognizer` from `ScanbotSDK`.
In your `Activity` or `Service` class:

```kotlin
import io.scanbot.sdk.ScanbotSDK
import io.scanbot.sdk.ocr.OpticalCharacterRecognizer

	...

	val ocrRecognizer = ScanbotSDK(this).ocrRecognizer()
```

To achieve a better OCR quality you can enable an additional image binarization in `OcrSettings`:

```kotlin
ScanbotSDKInitializer()
    .useOcrSettings(OcrSettings.Builder().binarizeImage(true).build())
    ...
    .initialize(this)
```
⚠️ Note: currently the binarization option for `OcrSettings` is not supported when file storage encryption is enabled.

## Step 4 - Run OCR

### On arbitrary images
You can run OCR on arbitrary image files (JPG or PNG) provided as file URIs:

```kotlin
import io.scanbot.sdk.process.PDFPageSize
import io.scanbot.sdk.entity.Language
import io.scanbot.sdk.ocr.process.OcrResult

	...

    val imageFileUris: List<Uri> = ...  // ["file:///some/path/file1.jpg", "file:///some/path/file2.jpg", ...]
    val languages = mutableSetOf<Language>()
    languages.add(Language.ENG)

    var result: OcrResult
    // with PDF as result:
    result = ocrRecognizer.recognizeTextWithPdfFromUris(imageFileUris, false, PDFPageSize.FIXED_A4, languages)

    // without PDF:
    result = ocrRecognizer.recognizeTextFromUris(imageFileUris, false, languages)
```

As `OpticalCharacterRecognizer#recognizeTextWithPdfFromUris()` doesn't compress input images under the hood, the resulting PDF file might become bigger. Make sure to compress images before passing them to `OpticalCharacterRecognizer`.

### On RTU UI `Page` objects
If you are using our **RTU UI Components**, you can use the corresponding methods to pass a list of RTU UI `Page` objects:

```kotlin
import io.scanbot.sdk.persistence.Page
import io.scanbot.sdk.process.PDFPageSize
import io.scanbot.sdk.entity.Language

	...

    val pages: List<Page> = ... // e.g. snap some pages via RTU UI DocumentScannerActivity
    val languages = mutableSetOf<Language>()
    languages.add(Language.DEU)

    var result: OcrResult
    // with PDF as result:
    result = ocrRecognizer.recognizeTextWithPdfFromPages(pages, PDFPageSize.FIXED_A4, languages)

    // without PDF:
    result = ocrRecognizer.recognizeTextFromPages(pages, languages)
```

Please note: The OpticalCharacterRecognizer uses the **document image** (cropped image) of a `Page` object. Thus, make sure all `Page` objects contain document images.

## OCR Results
In case of running OCR with PDF the result object contains the searchable PDF document with the recognized text layer (aka. sandwiched PDF document):

```kotlin
val pdfFile: File = result.sandwichedPdfDocumentFile
```

In all cases the OCR result also contains the recognized plain text as well as the bounding boxes and text results of recognized paragraphs, lines and words:

```kotlin
val text: String = result.recognizedText // recognized plain text

// bounding boxes and text results of recognized paragraphs, lines and words:
val paragraphs: List<OcrResultBlock> = result.paragraphs
val lines: List<OcrResultBlock> = result.lines
val words: List<OcrResultBlock> = result.words
```

See the API reference of the [`OcrResult`](https://scanbotsdk.github.io/documentation/android/api/io/scanbot/sdk/ocr/process/OcrResult.html) class for more details.
