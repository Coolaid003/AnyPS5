# libSceNet

## add Functional

- [sceNetSend, sceNetSendto and sceNetSendmsg](../../../core/libs/prx/libSceNet/Export.cpp) (libSceNet) without an address on a stream socket on which `sceNetConnect` was never called and that was not accepted, such as a new or a listening one, fail with `ENOTCONN` without asking the host, as libkernel's `send` does after FreeBSD 11.4's [`sosend_generic`](https://github.com/freebsd/freebsd-src/blob/8c639945a44588f6cfdddfb057bb5aad88735da0/sys/kern/uipc_socket.c#L1260-L1292); Linux would answer `EPIPE`. Such a send on a socket that is also shut for sending gets `ENOTCONN` too, where `sosend_generic` reports `EPIPE` first. Not measured on a console.
