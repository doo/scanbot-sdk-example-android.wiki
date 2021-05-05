Our **Classical UI Components** allows you to build your own flexible and fully customizable UI Activities. These Views, Handlers, Controllers, etc. are easy to integrate and customize and can be used in your Activities to implement the most common tasks from the Scanbot SDK.

For example:

- Document Scanning
  * `ScanbotCameraView`
  * `PolygonView`
  * `ShutterButton`
  * `DocumentAutoSnappingController`
  * `ContourDetectorFrameHandler`
  * `ContourDetector`
  * `FinderOverlayView` / `AdaptiveFinderOverlayView` / `ZoomFinderOverlayView`

- Image Processing and Filters
  * `ImageProcessor`
  * `FilterPredictor`

- Image Cropping
  * `EditPolygonImageView`
  * `MagnifierView`
  * `ContourDetector`
  * `ImageProcessor`

- Barcode and QR-Code Scanning
  * `ScanbotCameraView`
  * `BarcodeDetectorFrameHandler`
  * `BarcodeAutoSnappingController`
  * `FinderOverlayView`

- MRZ Scanning
  * `ScanbotCameraView`
  * `MRZScannerFrameHandler`
  * `MRZScanner`
  * `ContourDetector`

- SEPA PayForm Scanning
  * `ScanbotCameraView`
  * `PayFormScannerFrameHandler`
  * `PayFormScanner`

- Disability Certificate Scanning
  * `ScanbotCameraView`
  * `DCScannerFrameHandler`
  * `DCScanner`
  * `ContourDetector`

- European Health Insurance Cards (EHIC) Scanning
  * `ScanbotCameraView`
  * `HealthInsuranceCardScannerFrameHandler`
  * `HealthInsuranceCardScanner`

- Generic Document Recognizer
  * `ScanbotCameraView`
  * `GenericDocumentRecognizerFrameHandler`
  * `GenericDocumentRecognizer`

- License Plate Scanner
  * `ScanbotCameraView`
  * `LicensePlateScannerFrameHandler`
  * `LicensePlateScanner`

- Text Data Scanner
  * `ScanbotCameraView`
  * `GenericTextRecognizerFrameHandler`
  * `GenericTextRecognizer`

- ID Card Scanning
  * `ScanbotCameraView`
  * `IdCardScannerFrameHandler`
  * `IdCardScanner`

- PDF Files Creation
  * `PDFRenderer`
  * `PageFileStorage`
  * `PageProcessor`

- TIFF Files Generator
  * `TIFFWriter`

## Examples and Java Docs

For more details about these components please check our Example Apps
- https://github.com/doo/scanbot-sdk-example-android/tree/master/classical-components-demo

and Java API Docs:
- https://scanbotsdk.github.io/documentation/android/api/
