- [ ] As is common with networking, your protocol should operate using a big-endian (BE) byte order.
This means that packet headers, etc. should use BE, but it doesn’t apply to the (potentially
compressed) audio data being sent. With the exception of M1 and M2 Macs, most PCs and
laptops use little-endian x86 64, meaning your protocol fields should be decoded after receiving
them but before using them. As such, on every platform you may use the following functions for
endianness conversion:
2
* htobe64 and be64toh for 64-bit integers. Found in the header endian.h, which should be
included after defining the macro BSD SOURCE (see the relevant man pages for more details).
* htonl and ntohl for 32-bit integers. Found in the header arpa/inet.h.
* htons and ntohs for 16-bit integers. Found in the header arpa/inet.h.
For 32-bit and 16-bit integers, you may also use the functions provided in endian.h. For all these
functions, hton means the conversion is from the host byte order to the network (BE) byte
order, and ntoh performs the reverse.
Failing to perform this conversion means your protocol may not be able to communicate to a client
or server with a different endianness.
NOTE: as mentioned, you do not have to swap the byte order of the audio data. This is because
this is a property of the audio data being sent, not of the protocol. As such, a client on a big-endian
system should still be able to play little-endian audio data, and this is what your program should
do.
- [ ] Your program should be able to simulate an unreliable connection. A command-line argument
* Randomly dropped packages on the receiving end.
* Randomly swapped packages before sending on the sending end.
* Random delay times, with configurable min and max delay time (in milliseconds).
- [ ] Your program has to implement 4 (or more) quality levels. While streaming, your program should
continually check whether the connection is reliable enough and, if necessary, adjust its quality level
accordingly. So, if the connection is not reliable enough for the current quality level, the quality
should be decreased. If the connection is stable enough, the quality should be increased. When
the connection is unreliable, you will have to decrease the amount/quality of data you send. You
can judge connection quality by, for example, detecting dropped packets on either side, or buffer
underruns on the client side. See Section A.7 for some information on implementing comp