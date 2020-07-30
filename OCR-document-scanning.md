## Setting up project

The OCR feature is provided in our Scanbot SDK package 2. You have to add the following dependency for it:

    compile "io.scanbot:sdk-package-2:$latestVersion"

Then, you have to add these permissions to your AndroidManifest.xml

    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

The OCR module of the Scanbot SDK requires training data files (aka. tessdata) for every language to perform text recognition. For each desired OCR language a corresponding training data file must be installed in the internal working directory of the Scanbot SDK. Furthermore the special data file `osd.traineddata` is required and must be installed. It is used for orientation and script detection. The Scanbot SDK ships with no training data files by default to keep the package small in size.

You have to specify a local assets folder of your app as source URI for `ocr_blobs_path`:

    <meta-data android:name="ocr_blobs_path" android:value="my_traineddata/" />

In this case you have to download required OCR traineddata language files manually and place them in the application assets directory of your project: `assets/my_traineddata/`. The Scanbot SDK will fetch the OCR language files from this assets folder.

**Please note:** Scanbot SDK supports training data files of Tesseract version **4.1**. But it still has the back compatibility with versions 4.00/3.04/3.05.
Please find a list of all supported languages in the [Tesseract wiki](https://tesseract-ocr.github.io/tessdoc/Data-Files#data-files-for-version-400-november-29-2016).


## Preparing the data

To prepare OCR traineddata files call `.prepareOCRLanguagesBlobs(true)` in `ScanbotSDKInitializer`

    val licenseInfo = ScanbotSDKInitializer()
        .license(this, "")
        .prepareOCRLanguagesBlobs(true)
        ...
        .initialize(this)
 
`ScanbotSDKInitializer` will automatically fetch all `*.traineddata` files from the `assets/my_traineddata/` assets folder. After fetching all training data files will be cached in an internal application folder.

## Preparing the pages

The OCR engine works with prepared optimized images. More specifically, it takes an image from a page which is stored as `PageEntity.ImageType.OPTIMIZED`. By default, `PageFactory` does not provide this image for you, so it is up to you to pre-process the image and save it.

Typically it is done like this:

    File imageFile = pageStoreStrategy.getImageFile(page.getId(), PageEntity.ImageType.ORIGINAL);

    Bitmap result = contourDetector.processImageF(
                    imageFile.getPath(),
                    polygon,
                    ContourDetector.IMAGE_FILTER_NONE
    );

    File optimizedFile = pageStoreStrategy.getImageFile(page.getId(), PageEntity.ImageType.OPTIMIZED);

    result.compress(Bitmap.CompressFormat.JPEG, 80, new FileOutputStream(optimizedFile));

Or you can use `PageFactory#buildPage(Bitmap image)` and `PageFactory#buildPage(byte[] image)` methods, which stores original input image bitmap or byte array as `PageEntity.ImageType.OPTIMIZED` image file and returns prepared `Page`.

## Recognizing text

When all required blobs are fetched, you can create documents using `OpticalCharacterRecognizer`. It will run the text recognition and compose a PDF file as an option.
Also `OpticalCharacterRecognizer` provides the method that returns a set of all installed languages `Set<Language>`.

    scanbotSDK.ocrRecognizer().getInstalledLanguages()
    
Installed languages - all languages for which OCR binaries are fetched and present on local filesystem.

To perform recognition with a composed PDF use:

    scanbotSDK.ocrRecognizer().recognizeTextWithPdfFromPages(
        pages: List<io.scanbot.sdk.persistence.Page>, 
        pageSize: io.scanbot.sdk.process.PDFPageSize, 
        languages: Set<io.scanbot.sdk.entity.Language>): io.scanbot.sdk.ocr.process.OcrResult
        
Where:

* `pages` to perform OCR on.
* `pageSize` specifies the desired page size (media box size) for PDF rendering operations.
* `languages ` to perform recognition with. 

It returns the `OcrResult` which consists of recognized text and a composed PDF. `io.scanbot.sdk.ocr.process.OcrResult` contains `Document` object - `ocrResult.sandwichedPdfDocument` and generated sandwiched PDF file `ocrResult.sandwichedPdfDocumentFile`.

To get the recognized text only, use:

    scanbotSDK.ocrRecognizer().recognizeTextFromPages(
        pages: List<io.scanbot.sdk.persistence.Page>, 
        languages: Set<io.scanbot.sdk.entity.Language>): io.scanbot.sdk.ocr.process.OcrResult

To get the recognized text for all pages call:

    ocrResult.getRecognizedText()
        
Also `OcrResult` contains the list of `OCRPage` objects with recognized text paragraphs, text lines and words `OcrResultBlock` blocks with detected content information. 

Every `OcrResultBlock` contains:

* `text` - the recognized text within the receivers bounding box.
* `boundingBox` - the bounding box of the receiver in normalized unit coordinate space Left, Top:(0.0, 0.0) - Right, Bottom(1.0, 1.0).
* `boundingBoxWithImageSize ` - the bounding box of the receiver in absolute image coordinate system.
* `confidenceValue` - the confidence value describes how confident the OCR engine was when detecting the letters and words. Ranges from 0.0 (not confident) to 100.0 (very confident).
* `blockType` - the type of the block `OcrResultBlockType.PARAGRAPH`, `OcrResultBlockType.LINE` or `OcrResultBlockType.WORD`.
