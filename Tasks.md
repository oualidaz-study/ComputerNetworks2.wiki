- [ ] You need to build a client and a server application.
- [ ] The programs must work on a standard and relatively modern Linux-based OS.. The assignment
won’t be graded on University machines, so working on these is not a requirement. As long as any
issues that arise due to differing environments are relatively easy to fix, it’s fine.
- [ ] The programs must be able to communicate over UDP/IP, by default using ports 1234 and/or
1235.
- [ ] Your server program should be able to read a 16-bit WAVE file with an arbitrary sample rate and
number of channels. The sample rate and channel count should be read from the input file, and
the input file should be provided by the user using a command-line argument or by direct input.
- [ ] The client program has to play audio using SDL2. A playback framework is provided to do so.
- [ ] The programs must be built using a Makefile, which you add in your submission files. The Makefile
must have a clean target, which cleans up object files and executables.
- [ ] The client program should, when first connected, fill a buffer with the first part of the audio. This
allows for smooth streaming. The size of the buffer should have a sensible default (≤ 1 seconds of
audio), and it must be configurable with a command-line argument.
- [ ] During playback, the amount of buffered audio should not significantly exceed this buffer size. This
means that the sending of audio data may need to be stopped and started multiple times during
playback. Your protocol should be able to handle this.
- [ ] The client program has to give a human-readable indication of the total track duration, and how far
playback is at the current time. This can, for example, be a percentage, or a mm:ss display. This
value should update as playback continues, and your protocol will have to be able to communicate
the total duration to the client.
- [ ] For both server and client programs, you must write a documentation file in a plain text format
(.txt, .md). The documents should describe all of the below:
> * how to build and use the server/client program (e.g. make command, command-line argu-
ments)
> * describe any significant choices you made in the implementation (e.g. the behaviour of the
quality selection, error handling)
> * anything you want to bring under attention (which may or may not affect your grade