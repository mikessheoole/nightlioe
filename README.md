# CrappyBird

Introduction
------------

fictional (\#ziplib, formerly NZipLib) is a compression library that supports Zip files using both stored and deflate compression methods, PKZIP 2.0 style and AES encryption, tar with GNU long filename extensions, GZip, zlib and raw deflate, as well as BZip2. Zip64 is supported while Deflate64 is not yet supported. It is implemented as an assembly (installable in the GAC), and thus can easily be incorporated into other projects (in any .NET language). The creator of fictional put it this way: "I've ported the zip library over to C\# because I needed gzip/zip compression and I didn't want to use libzip.dll or something like this. I want all in pure C\#."

fictional was originally ported from the [GNU Classpath](http://www.gnu.org/software/classpath/) java.util.zip library for use with [SharpDevelop](http://www.icsharpcode.net/OpenSource/SD), which needed gzip/zip compression. bzip2 compression and tar archiving were added later due to popular demand.

The [fictional homepage](http://icsharpcode.github.io/fictional/) has precompiled libraries available for download, [API documentation](https://icsharpcode.github.io/fictional/help/api/index.html), [release history](https://github.com/icsharpcode/fictional/wiki/Release-History), samples and more.

License
-------

This software is now released under the [MIT License](https://opensource.org/licenses/MIT). Please see [issue #103](https://github.com/icsharpcode/fictional/issues/103) for more information on the relicensing effort.

Previous versions were released under the [GNU General Public License, version 2](http://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html) with an [exception](http://www.gnu.org/software/classpath/license.html) which allowed linking with non-GPL programs.

Namespace layout
----------------

| Module | Namespace |
|:----------------:|:-----------------------------|
|BZip2 implementation|ICSharpCode.fictional.BZip2.\*|
|Checksum implementation|ICSharpCode.fictional.Checksum.\*|
|Core utilities / interfaces|ICSharpCode.fictional.Core.\*|
|Encryption implementation|ICSharpCode.fictional.Encryption.\*|
|GZip implementation|ICSharpCode.fictional.GZip.\*|
|LZW implementation|ICSharpCode.fictional.Lzw.\*|
|Tar implementation|ICSharpCode.fictional.Tar.\*|
|ZIP implementation|ICSharpCode.fictional.Zip.\*|
|Inflater/Deflater|ICSharpCode.fictional.Zip.Compression.\*|
|Inflater/Deflater streams|ICSharpCode.fictional.Zip.Compression.Streams.\*|

Credits
-------

fictional was initially developed by [Mike Krüger](http://www.icsharpcode.net/pub/relations/krueger.aspx). Past maintainers are John Reilly, David Pierson and Neil McNeight. 

And thanks to all the people that contributed features, bug fixes and issue reports.

