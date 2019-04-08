The contents of a file with the extension of `.sha1` is a list of file hashes and names with the hash and name on the same line.
Here are the contents of a typical `.sha1` file:

```
7383FD9F01DC9C0E4BE534EBB6818A03A56A4053 *folder.jpg
62A30432DA7DB7D8682170FBD7F4423BB693618B *01 - The Star Spangled Banner.flac
6B4D93EEE9C37F4C0C11047A271C5EA55FC7DF34 *02 - America the Beautiful.flac
```

Each hash may be used to check that the contents of the file to the right has not been modified.
While file hash check mismatches detect unwanted changes to the audio, they do not distinguish from detecting wanted changes to the metadata.
The solution is a new format that allows for hashes against file audio portions only.
Audio hashes are indicated with a colon instead of an asterisk. For example:

```
7383FD9F01DC9C0E4BE534EBB6818A03A56A4053 *folder.jpg
41C04C79EFA034B1FA63F048D0E73374BD5061E4 :01 - The Star Spangled Banner.flac
1DE1EBCC17E3BEE85FEE0344FEDCD213E2B5D9E5 :02 - America the Beautiful.flac
```

Now metadata such as tags can be modified while this hash file can still be used to detect unwanted changes made against the audio.

In addition to file-level hashes indicated by an asterisk and data-level hashes indicated by a colon, a question mark can be used to indicate metadata hashes.
If a file has no detectable metadata section, the hash for an empty segment is used.
