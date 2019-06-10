Usage
-----

`Filebert [/s:<scope>] [/h:<hashes>] [/v:<validations>] [/R] [/flacrip] [/mp3rip] [/tags] [/webcheck] [/strict] [/f:<wildcard>] [/x:<exclusion>] [/out:<mirror>] [/p:<counter>] [/k] <fileOrFolder>`

`FilebertWin [/s:<scope>] [/h:<hashes>] [/v:<validations>] [/R] [/flacrip] [/mp3rip] [/tags] [/webcheck] [/strict] [/f:<wildcard>] [/check] [<fileOrFolder>]`

### Control the scope of console output with the `/s` switch

Five increasing levels of diagnostic reporting is available with the `/s` switch.
This setting does not affect the actual checks being performed - only how much is reported.

#### Options

* `Quiet`: Shows errors only.
* `Terse`: Shows warnings and errors only.
* `Lucid`: Shows advisories, warnings and errors.
* `Verbose`: Shows noise, advisories, warnings and errors. Shows program version too.
* `Detail`: Shows everything.

#### Examples

* Use `/s:Detail` to see the most detailed diagnostic messages.

### Generate hashes with the `/h` switch

#### Overview

Filebert's primary function is to validate media files while providing some repair capability.
As a secondary function, Filebert also generates hashes of entire files or segments of files.
If any file-level hashes are enabled, the console output transforms into a form that is suitable for a hash file.
This combines the steps of checking file integrity with hash generation of the files being checked
and shows the combined results.

#### Options

* `Intrinsic`: generates hashes used for quick checks (FLAC, MP3, OGG, PNG).
* `FileMD5`: generates console output suitable for a `.md5` digest file.
* `FileSHA1`: generates console output suitable for a `.sha1` digest file.
* `FileSHA256`: generates console output suitable for a `.sha256` digest file.
* `MetaSHA1`: generates console output suitable for a `.sha1x` file.
* `MediaSHA1`: generates console output suitable for a `.sha1x` file.
* `PcmMD5`: generates audio segment MD5 hashes for `.flac` and `.wav` files.
* `PcmCRC32`: generates audio segment CRCs for `.flac` and `.wav` files.

For more information on the three SHA1 choices, see [The .sha1x file format](../wiki/the-.sha1x-file-format).

The default setting is '/h:Intrinsic` as shown next.
Intrinsic checks have little or no penalty while non-intrinsic checks are resource intensive.

[[Images/Diags-Run/Defaults.png]]

The next example shows console output using `/h:Intrinsic,FileSHA1`.

[[Images/Diags-Run/Generate1.png]]

Diagnostic lines are interpreted as comments by prefixing them with semicolons.
This output is suitable to copy and paste to a `.sha1` file.

#### Examples

* Use `/h:Intrinsic,PcmMD5` to generate `.flac` MD5 hashes for comparison to their stored MD5s.
* Use `/h:Intrinsic,PcmCRC32` to generate `.flac` or `.wav` CRCs that should match their rip `.log` copy CRCs.
(Note that this CRC is automatically generated when rip checking is enabled.)
* Use `/h:SHA256` to generate SHA256 hashes suitable to copy to a `.sha256` file.
Intrinsic checks aren't performed in this example.
* Use `/h:0` to disable all hash generation.

### Validate file existence and integrity with the `/v` switch

#### Overview

Filebert granularizes control over validation of hash files due to potentially long running times.
Existence checking of playlist files is also selectable.

#### Options

* `Exists`: Checks file references in `.cue`, `.m3u`, `.m3u8` files.
* `MD5`: Validates MD5 hashes in `.md5` files.
* `SHA1`: Validates SHA1 hashes in `.sha1` and `.sha1x` files.
* `SHA256`: Validates SHA256 hashes in `.sha256` files.

#### Examples

* Use `/v:Exists,MD5,SHA1,SHA256` to enable all hash validations and file reference checks.
* Use `/v:0` to disable all hash validations and file reference checks.

### Check EAC, XLD rips with the `/flacrip`, `/mp3rip`, `/tags`, `/webcheck` switches

Filebert performs checking of compact disc rips made with either the EAC or XLD programs.
Combining rip checking with `/R` will also enable repairing of bad `.cue` file references.
Combining the switches below with the `/strict` switch indicates whether the folder contains an archival quality CD rip.

#### Switches

* `/flacrip`: Verifies integrity of `.log`, `.flac` and `.cue` files.
* `/mp3rip`: Verifies integrity of `.log`, `.mp3` and `.cue` files.
* `/tags`: Performs rip-level analysis of `.flac` tags.
* `/webcheck`: Validates EAC self-hash by sending `.log` contents to EAC server.

#### Examples

For rip check examples, see the wiki [Home](../wiki/home).
