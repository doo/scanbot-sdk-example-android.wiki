Our **Classical UI Components** allows you to build your custom UI Activities which are very flexible and fully customizable. It is a set of easy to integrate and customize Views, Handlers, Controllers, etc. which can be used in your Activities to implement the most common tasks in Scanbot SDK. 

For example:

- Document Scanning
  * `ScanbotCameraView`
  * `PolygonView`
  * `ShutterButton`
  * `AutoSnappingController`
  * `ContourDetectorFrameHandler`
  * `ContourDetector`
  * `FinderOverlayView`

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

- Disability Certificates Scanning
  * `ScanbotCameraView`
  * `DCScannerFrameHandler`
  * `DCScanner`
  * `ContourDetector`

- European health insurance cards (EHIC) Scanning
  * `ScanbotCameraView`
  * `HealthInsuranceCardScannerFrameHandler`
  * `HealthInsuranceCardScanner`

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
- [API Docs (net.doo.snap, io.scanbot)](https://scanbotsdk.github.io/documentation/android/api/net.doo.snap/)
- [API Docs (io.scanbot.sdk)](https://scanbotsdk.github.io/documentation/android/api/io.scanbot.sdk/)
