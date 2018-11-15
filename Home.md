Filebert is a Windows program that scans directories for media files and verifies the integrity of those files. Detailed content reports may optionally be produced. At this time the following types are supported:

`ape, asf/wmv/wma, avi/divx, cue, db (Thumbs), flac, flv, gif, ico, jpg/jpeg, log (EAC), log (XLD), m3u, m3u8, m4a, md5, mkv/mka, mov/qt, mp3, mp4, mpg/mpeg/vob, ogg, png, sha1, sha1x, sha256, wav`

Filebert will verify any internal CRC or self-hash against the file contents and report mismatches caused by bit rot, truncation, tampering, etc. Types that store CRCs and self-hashes include FLAC, JPEG, MP3 (LAME only), OGG, PNG, and EAC and XLD logs. Filebert makes no assumption of content based on extension - every file's contents are analyzed for its actual type. Total errors will be displayed at the end along with total file counts. Zero errors and zero warnings are good.

Some reported issues may also be repaired. This is a two-step process. First, repairs must be enabled with the `/R` switch (or checking the box). Then each repair must be requested by pressing the Repair button. (Or confirming in the console version.)

Here is an example screen with the contents of an MP3 analyzed:

[[Images/Diags-Run/MP3-RedNightmare.png]]

A red nightmare indeed.

The settings are permanently displayed with the analysis results organized into tabs below the settings. At the bottom are diagnostic messages.  There is one tab per file type plus the console tab which is always on the left. The console tab provides output that is identical to the console version of the program.
