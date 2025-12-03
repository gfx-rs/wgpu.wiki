An approach of cross compilling the binaries on host then using various tools such as adb and ssh to transfer the test binaries over to run them can be used.

Below are example configuration and runner scripts that can be used to perform this yourself.

# Android
<details>
<summary>.cargo/config.toml</summary>

```
[target.aarch64-linux-android]
# Runner script is written in powershell
runner = ["pwsh", "-File", "<runner location>run-on-android.ps1"]
rustflags = [
    "-C", "linker=clang",
    "-C", "link-arg=-fuse-ld=lld",
    "-C", "link-arg=--target=aarch64-linux-android",
    "-C", "link-arg=--sysroot=<ndk/sysroot location>",
    "-C", "link-arg=-B<ndk/sysroot location>/usr/lib/aarch64-linux-android/<version>",
    "-C", "link-arg=-L<ndk/sysroot location>/usr/lib/aarch64-linux-android/<version>",
    "-C", "link-arg=-L<ndk/sysroot location>/usr/lib/aarch64-linux-android",
    "-C", "link-arg=-L<ndk location>/toolchains/llvm/prebuilt/<host>/lib/clang/20/lib/linux/aarch64"
]
```

</details>

<details>
<summary>run-on-android.ps1</summary>

```
param(
    [string]$BinaryPath,
)

$ErrorActionPreference = "Stop"

# /data/local/tmp is the most common directory where arbitrary binaries can be ran
$RemoteDir  = "/data/local/tmp/runner"
$BinaryName = Split-Path -Leaf $BinaryPath
$RemotePath = "$RemoteDir/$BinaryName"

adb push --sync "$BinaryPath" "$RemotePath" *>$null

adb shell "chmod 755 $RemotePath"

$EscapedArgs = $args | ForEach-Object {
    if ($_ -match " ") {
        "`"$_`""
    } else {
        $_
    }
}

$LinuxArgs = $EscapedArgs -join " "
# Set LD_LIBRARY_PATH to the location of libc++_shared.so
$DeviceCmd = "cd $RemoteDir && LD_LIBRARY_PATH=$RemoteDir ./$BinaryName $LinuxArgs"

adb shell "$DeviceCmd"
exit $LASTEXITCODE
```

</details>

All android binaries link to `libc++_shared.so`. Remember to put a copy alongside the binaries.