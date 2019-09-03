### Problem

The contents of a file with the extension of `.sha1` is a list of file hashes and names with the hash and name on the same line.
Here are the contents of a typical `.sha1` file:

```
7383FD9F01DC9C0E4BE534EBB6818A03A56A4053 *folder.jpg
62A30432DA7DB7D8682170FBD7F4423BB693618B *01 - My First Song.flac
6B4D93EEE9C37F4C0C11047A271C5EA55FC7DF34 *02 - My Swan Song.flac
```

Each hash may be used to check that the contents of the file to its right has not been modified.
While file hash mismatches detect unwanted changes to the audio, they do not distinguish from detecting the wanted changes to the metadata.

### Solution

The solution is the 'SHA1x' format that allows for hashes against audio portions of a file only:

* Audio hashes are indicated with a colon.
* The asterisk and space indicators of the SHA1 format may be supplied to indicate file-level hashes.
* A question mark may be supplied to indicate a metadata hash.
* If a file has no discernible metadata section then the file hash is used as its media hash and an empty segment hash as its metadata hash.
* Contents are encoded in UTF-8.

### Example `.sha1x` file

```
7383FD9F01DC9C0E4BE534EBB6818A03A56A4053 *folder.jpg
41C04C79EFA034B1FA63F048D0E73374BD5061E4 :01 - My First Song.flac
1DE1EBCC17E3BEE85FEE0344FEDCD213E2B5D9E5 :02 - My Swan Song.flac
```

With this example,
tags or other metadata may be modified while this `.sha1x` file can still be used to detect unwanted changes made against the audio portion.
Even changes in padding of `.mp3` or `.flac` files will not alter the media SHA1.

### Usage

* Use `/h:MediaSHA1` to generate media SHA1 hashes.
* Use `/h:MetaSHA1` to generate metadata SHA1 hashes.
Typically though, only media SHA1 values are used.

### Example session

Next is a typical command line that includes intrinsic checks and reduces reporting scope to show only warnings or errors.

```
filebert /s:Terse /h:Intrinsic,MediaSHA1 Lib > MyHashes.sha1x
```

The output of the above command creates a `.sha1x` file of media hashes of files in the `Lib` folder tree.
The `Intrinsic` option was supplied to include basic diagnostics in the same pass.
To remove the implicit media-type filter of Filebert, add the asterisk wildcard with the `/f:*` switch.

Next this file is validated - known as roundtripping.

```
filebert MyHashes.sha1x
```

The second command takes the process full circle with Filebert validating the hashes that it had created.

### Summary

Media-specific hashes permit easy comparison of a file's media while ignoring differences in metadata.
