# Inno Setup 6.7.4

Unmodified Inno Setup compiler as a portable folder, for use as a [Packsy](https://github.com/0xemgy/packsy) package.
Binaries are stored with Git LFS.

```toml
"tools/inno_setup" = { url = "<url of this repository>", ref = "v6.7.4", symlink = true }
```

Compile a script with `ISCC.exe <script>.iss`.

## How this package was created

1. Download [innosetup-6.7.4.exe](https://github.com/jrsoftware/issrc/releases/download/is-6_7_4/innosetup-6.7.4.exe)
   (project page: https://jrsoftware.org/isinfo.php).
   SHA-256: `a549929319f9120716677c685535ca4671e4b937b5fdc87e2585f32d8eb30e8c`, signed by Pyrsys B.V.
2. Unpack it in portable mode, which does not register anything in Windows:

   ```bat
   innosetup-6.7.4.exe /PORTABLE=1 /VERYSILENT /SUPPRESSMSGBOXES /NOICONS /CURRENTUSER /DIR=C:\path\to\this\repository
   ```
3. Delete the folder `Examples`.
4. Commit, tag `v6.7.4`.

License: [license.txt](license.txt). It allows use and redistribution, also commercially.
