# Prebuilt binaries

Built from commit bbccfdfa2638978222864b8bdf8e2257ee9008e8 of the main branch by `tools/build-native.sh` (native-arm64.tar.zst) and
`tools/build-boot.sh` (boot-native-holo.img, installer.img). The installer downloads them and checks them against
`manifest.json`. This branch is replaced by each new build (`tools/publish-prebuilt.sh`).
