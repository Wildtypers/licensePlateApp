# License Plate Reader

A Flutter prototype for a parking permit project at Northwood High School. The phone camera reads text with Google ML Kit. A separate screen lets you maintain a local vehicle list in SQLite.

## Try a sample plate

1. Print `TEST 123` on a sheet of paper. Open **Phone Scanner** and point the camera at it. Look for the cropped text and the normalized reading, `TEST123`.
2. In **Upload Record**, tap **+**, enter `TEST123` and `Sedan`, and tap **Done**. Reopen the list to see the saved record.

The scanner and vehicle list currently work independently. Reading text alone does not establish permit status.

## How it works

- The [camera screen](lib/pages/second_page.dart) samples every 30th frame and skips frames while recognition is running. It crops the first text block ML Kit finds, removes whitespace and converts the result to uppercase.
- The [records screen](lib/pages/third_page.dart) takes manual entries. The [database service](lib/services/database_service.dart) stores the plate and vehicle type on the device.

## Run on Android

Use Flutter with a compatible Dart 3.x SDK (3.9.2 or later) and an Android device with a camera. On case-sensitive filesystems, make sure the model imports match [lib/models/license.dart](lib/models/license.dart).

```sh
flutter pub get
flutter devices
flutter run
```

Grant camera access when prompted. The scanner assumes NV21 input and a 90° rotation.

## Next step

Let the user review a scan before looking it up in SQLite. Test recognized, unknown and ambiguous plates with fictional data.
