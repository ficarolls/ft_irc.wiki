# Project requirements

Create an IRC server. Several IRC clients exist. You have to choose one of them as a reference. Server should support one of the IRC clients. Your reference client must be able to connect to your server without encountering any error. Server should not handle server-server communication. Client must be able to:
* authenticate
* set a nickname
* set a username
* join a channel
* send and receive private messages
* server must handle multiple clients at the same time
* all the messages sent from one client to a channel have to be forwarded to every other client that joined the channel
* server must have operators and regular users.
* server should have to implement the commands that are specific to operators
* file transfer
* a bot

# Technical requirements

Program should not crash in any circumstances (even when it runs out of memory), and should not quit unexpectedly. Code must compile with the C++ 98 standard.

## Implementation requirements

* Forking is not allowed. All I/O operations must be **non-blocking**.
* Only **1** `poll()` (or equivalent) can be used for handling all these operations (`read`, `write`, but also `listen`, and so forth).
> Because you have to use non-blocking file descriptors, it is possible to use `read`/`recv` or `write`/`send` functions with no `poll()` (or equivalent), and your server wouldn’t be blocking. But it would consume more system resources. Thus, if you try to `read`/`recv` or `write`/`send` in any file descriptor without using `poll()` (or equivalent), your grade will be 0.
* Communication between client and server has to be done via **TCP/IP** (v4 or v6).

## Project submit requirements

* Program name: **ircserv**
* Files in project: **Makefile, \*.{h, hpp}, \*.cpp, \*.tpp, \*.ipp, an optional configuration file**
* Makefile rules: **NAME, all, clean, fclean, re**
* Arguments:
    * **port**: The listening port
    * **password**: The connection password

Executable will be run as follows:
```bash
./ircserv <port> <password>
```
* **port**: The port number on which your IRC server will be listening to for incoming IRC connections.
* **password**: The connection password. It will be needed by any IRC client that tries to connect to your server.

### Compile requirements

* You have to turn in a **Makefile** which will compile your source files. It must not relink.
* Your **Makefile** must at least contain the rules: **$(NAME)**, **all**, **clean**, **fclean** and **re**.
* Compile your code with `c++` and the flags `-Wall -Wextra -Werror`
* Your code must comply with the C++ 98 standard. Then, it should still compile if you add the flag `-std=c++98`.
* Any external library and **Boost** libraries are forbidden.

### External functions requirements

Everything in C++ 98. `socket`, `setsockopt`, `getsockname`, `getprotobyname`, `gethostbyname`, `getaddrinfo`, `freeaddrinfo`, `bind`, `connect`, `listen`, `accept`, `htons`, `htonl`, `ntohs`, `ntohl`, `inet_addr`, `inet_ntoa`, `send`, `recv`, `signal`, `lseek`, `fstat`, `fcntl`, `poll` (or equivalent).

> Since **MacOS** doesn’t implement `write()` the same way as other **Unix OSes**, you are allowed to use `fcntl()`. You must use file descriptors in non-blocking mode in order to get a behavior similar to the one of other **Unix OSes**.

> However, you are allowed to use `fcntl()` only as follows:
```
fcntl(fd, F_SETFL, O_NONBLOCK);
```
Any other flag is forbidden.


[Project checklist](https://github.com/mharriso/school21-checklists/blob/master/ng_5_ft_irc.pdf)
