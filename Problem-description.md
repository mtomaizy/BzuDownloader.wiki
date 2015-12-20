Welcome to the BzuDownloader wiki!
Problem description
One way to handle the problem of storing large files is to break them into pieces that are placed on multiple disks or machines. At the same time, a way to download a data stream more quickly is to break it into parts and download
the different parts from different peers.( similar to the peer-to-peer file sharing protocol BitTorrent). By downloading streams in multiple small parts, the chance of the entire download failing is reduced (since each part can be restarted individually) and load is spread more evenly across the network.

In this project, you will build a multipart downloader that assembles a data stream from multiple, potentially endless, parts streaming individually from multiple machines. It allows the same part to be stored redundantly in multiple locations so it can be resilient to failures. Since the multipart streams you will be downloading may be unbounded and never end, your program will assemble the stream incrementally from its parts as they are downloaded,
displaying the file or streamed sequence of files (an animated sequence of images, for example) as the download progresses.

In later projects, you'll be asked to refine the problem itself. In this case however, the problem is largely fixed. You are given a particular protocol format (described below) and required to implement a single method,
Multipart.openStream, The openStream() method of the API returns an InputStream for reading from the multipart stream; the GUI then simply reads serially from this stream, but it could be used more
ambitiously, for interleaving the downloading of multiple streams, for example.

The breakdown of the stream into parts is specified in a special manifest stream. Your code will have to parse this stream, using it to determine which parts to download. Furthermore, these parts can themselves be manifest
streams, in which case your code should recursively stream the sub-segments. Both this parsing and the downloading process itself are naturally expressed as state machines.
A variety of failures can occur, and it will be up to you to figure out what
they are and decide how they should be handled.