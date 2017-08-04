So, let's remember that the point of an hardware video decoding/encoding unit is to provide a frame and get a result frame from the other side. So basically, encoded frame goes in, decoded frame goes out.

We'll first focus on storing the decoded frame in a buffer that can be displayed directly on the screen, so that video players could use this facility.
Then we'll see if it's possible to write a driver that provides simple decoding/encoding facilities for FFMPEG users.

## Workings of the driver

