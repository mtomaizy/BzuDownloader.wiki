## Specifications
## Manifest stream format
A manifest stream specifies how a given stream is broken into parts. Your program can assume that a URL points to a manifest stream if and only if the stream has the content type text/segments-manifest or its URL ends
with the suffix .segments Each part in a manifest stream is separated by a line containing two stars. 
For example, the file picture.jpg may be broken into three parts all stored
on the same machine:
http://machine1.birzeit.edu/picture.jpg-segment1
**
http://machine1.birzeit.edu/picture.jpg-segment2
**
http://machine1.birzeit.edu/picture.jpg-segment3

To download this stream, your program would download each part in succession, thus recreating the original file.
The manifest stream can give alternatives, so that a part, or several parts, can be stored redundantly in different locations:
http://machine1.birzeit.edu/picture.jpg-segment1
http://machine2.birzeit.edu/picture.jpg-segment1
**
http://machine1.birzeit.edu/picture.jpg-segment2
http://machine2.birzeit.edu/picture.jpg-segment2
**
http://machine1.birzeit.edu/picture.jpg-segment3
http://machine2.birzeit.edu/picture.jpg-segment3
 
for each part, if the first machine is not accessible, your downloader should try the second.
Manifest streams can also be recursive. For example, the manifest stream
http://machine1.birzeit.edu/endless.txt.segments might look like:
http://machine1.birzeit.edu/verse.txt
http://machine2.birzeit.edu/verse.txt
http://hermachine.birzeit.edu/verse.txt
**
http://machine2.birzeit.edu/chorus.txt
**
http://machine1.birzeit.edu/endless.txt.segments
Thus the last part of this manifest stream refers back to itself, so a client reading from your Multipart  mplementation would receive an endlessstream alternating between the contents of verse.txt and the contents of
chorus.txt .
Note also that in the preceding manifest stream there are three alternatives for verse.txt but only one for chorus.txt and endless.txt.segments . Like in BitTorrent, certain parts may only be hosted by certain servers. Then
again, it should never hurt if a nonexistent or perhaps even malformed URL is listed as an additional alternative source, since your code should be able to handle this and try a different alternative.

## GUI
Will be provided for you
Handling faults
A variety of failures may occur during execution, which your code should
deal with gracefully. These include network failures (e.g. the program
cannot download a file), manifest file syntax errors, and other failure
scenarios.