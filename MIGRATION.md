# Migration Guide

> [!NOTE]
> Commands here are for reference only.
> Make sure you understand them well before blindly copy pasting.

You should have added respective known buckets before migration.
Also, I assume buckets are added locally to `$env:SCOOP` instead of globally to `$env:SCOOP_GLOBAL`.

Certain manifests cannot be installed locally due to the non-portable nature,
in such case, I would add `sudo` prefix and `-g` suffix
and you are suggested to install gsudo first.

```powershell
# install gsudo, recommended
scoop uninstall main/sudo
scoop uninstall main/sudo -g
# NOTE: do NOT install gsudo globally to avoid permission loophole
scoop install main/gsudo
gsudo config PathPrecedence --global True

# OR use built-in sudo (24H2+), strongly discouraged
# NOT WORKING unless you are already in Administrator group
# sudo config --enable normal
```

## bulk-crap-uninstaller

```powershell
scoop uninstall sb/bulk-crap-uninstaller
scoop install extras/bulk-crap-uninstaller
```

## dosbox-x

```powershell
scoop uninstall sb/dosbox-x
scoop install extras/dosbox-x
```

## eden

```powershell
scoop uninstall sb/eden
scoop install games/eden
```

## eka2l1-latest

```powershell
mv $env:SCOOP/persist/eka2l1-latest $env:SCOOP/persist/eka2l1

scoop uninstall sb/eka2l1-latest
scoop install sb/eka2l1
```

## gdsdecomp

```powershell
scoop uninstall sb/gdsdecomp
scoop install games/gdsdecomp
```

## locale-remulator

```powershell
scoop uninstall sb/locale-remulator
scoop install extras/locale-remulator
```

## lunatranslator(-latest)

```powershell
# migrate config, only if you installed sb/lunatranslator-latest
mv $env:SCOOP/persist/lunatranslator-latest $env:SCOOP/persist/lunatranslator

scoop uninstall sb/lunatranslator sb/lunatranslator-latest
scoop install extras/lunatranslator
```

## pragtical-rolling

```powershell
scoop uninstall sb/pragtical-rolling
scoop install versions/pragtical-rolling
```

## spice-guest-tools

This is NOT directly a migration, but install another (read: better) tool instead.

```powershell
sudo scoop uninstall sb/spice-guest-tools

# download only, you have to run the installer yourself
scoop download sb/virtio-win

# this is NOT recommended
# sudo scoop install sb/virtio-win -g
```

## supermium

```powershell
scoop uninstall sb/supermium
scoop install extras/supermium
```

## tsugaru

```powershell
scoop uninstall sb/tsugaru
scoop install games/tsugaru
```

## Download only

> [!NOTE]
> Migration is unnecessary as these buckets are download only.

### dotnet-{8,9,10,11}-desktop-runtime

```powershell
scoop cache rm sb/dotnet-8-desktop-runtime sb/dotnet-9-desktop-runtime sb/dotnet-10-desktop-runtime sb/dotnet-11-desktop-runtime

scoop download versions/windowsdesktop-runtime-8.0 versions/windowsdesktop-runtime-9.0 versions/windowsdesktop-runtime-10.0 versions/windowsdesktop-runtime-11.0
# optionally install them
# sudo scoop install versions/windowsdesktop-runtime-8.0 versions/windowsdesktop-runtime-9.0 versions/windowsdesktop-runtime-10.0 versions/windowsdesktop-runtime-11.0 -g
```

### virtio-win(-guest-tools-){latest,stable}

```powershell
scoop cache rm sb/virtio-win-latest sb/virtio-win-stable sb/virtio-win-guest-tools-latest sb/virtio-win-guest-tools-stable

# download only, you have to run the installer yourself
scoop download sb/virtio-win
scoop download sb/virtio-win-guest-tools
```

### sarasagothic-superttc

```powershell
scoop cache rm sb/sarasagothic-superttc

# download only, you have to unpack & INSTALL FOR ALL USERS yourself
scoop download sb/sarasa-superttc
```

## Upstream binary

Not packaged in mainstream buckets.
Either maintain it in your own bucket, or download binaries from upstream.
Check `homepage` in the respective manifest.

- monitorian
- steamcloudfilemanager
- xboxdownload
