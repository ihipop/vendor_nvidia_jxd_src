# RR mocha tlk_daemon source repair

Base: arttttt/vendor_nvidia_jxd_src@a036219a4b6b84253989a870a9c132ddc27612ed.
The original source was compared byte-for-byte with the reference used for the previous build; the changed daemon is exactly the archived deployed candidate source.
ARM32 request ABI: 88 bytes, filename[64], enum and pointer fields; see the separate build/test compatibility headers in ihipop/mocha-rom-fixes.
Deployed binary SHA256: 08550677da750582542dd8beaea60d3889c15f29c0146bdb4574743dbf9d8b61.
The cloud build used the official NDK r21e sysroot and recorded host sanitizer tests. Device launch, tee domain, keystore state and a reboot were checked. Real TEE operations and long-term suspend/resume remain incompletely verified.
The reference NVIDIA source is not proven to be the exact original RR binary's source revision. This branch is for the RR/Android7.1 repair only; do not add it to the current LineageOS17.1 ROM.
RR packaging sets /system/vendor/bin/tlk_daemon to root:shell 0755 and tee_exec. That image metadata correction is archived in the integration repository; it is not an enforcement-mode change.
