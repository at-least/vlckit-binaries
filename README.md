# vlckit-binaries

Repackaged official [VideoLAN MobileVLCKit](https://github.com/videolan/vlckit)
xcframeworks so they can be consumed as Swift Package Manager `binaryTarget`s
(SPM only accepts `.zip`; VideoLAN ships `.tar.xz`).

Each release asset is the **unmodified** `MobileVLCKit.xcframework` from
`https://download.videolan.org/pub/cocoapods/prod/`, re-zipped verbatim.
Consumers pin the sha256 checksum. LGPL-2.1, per VideoLAN's own distribution.
