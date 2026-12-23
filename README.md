# VYRO Studio

## Build the IPA with Codemagic
1. Upload everything in this folder to the top level of a GitHub repository.
2. Sign in at codemagic.io with GitHub and add the repository.
3. Start a build with the **VYRO Studio unsigned IPA** workflow from `codemagic.yaml`.
4. Download `VYRO-Studio-unsigned.ipa` from the finished build.

## Install on iPhone
The IPA is unsigned. Sign and install it with Sideloadly or AltStore using your Apple ID.
With a free Apple ID the app expires after 7 days and must be reinstalled.

## Known limits
- Color effects (brightness, contrast, saturation, hue, blur, sepia and similar) do not work in the iOS web view.
- Export records in real time. Keep the app open until it finishes.
- To save an export, choose "Save Video" in the share sheet.
