# minitalk

English | [Français](README.fr.md)

A C client and server pair in which the client sends a text message to the server using only the `SIGUSR1` and `SIGUSR2` signals.

## Context

This is a project from the 42 curriculum. The repository contains its own small `ft_printf` library in `ft_printf/`.

## How it works

The server prints its process ID and waits. The client takes that PID and a message, and sends the message byte by byte, 8 bits per byte, least significant bit first. `SIGUSR1` means 1 and `SIGUSR2` means 0.

The exchange is paced by acknowledgements. After each bit, the client waits in a loop until the server sends `SIGUSR1` back.

On the server, the signal handler, installed with `sigaction` and `SA_SIGINFO`, records the bit and the sender's PID in one global integer: the PID is stored as positive for a 1 and negative for a 0. The main loop reads it, appends the bit, prints the byte once it has 8 bits, and then sends the acknowledgement. If the sender's PID changes, the partial byte is discarded.

## Dependencies

- A C compiler available as `cc`
- `make`
- `ar`
- A system with POSIX signals

## Build and usage

```sh
make
```

This builds `client` and `server`. `make clean` removes the `obj/` directory, `make fclean` also removes the executables and the library, and `make re` rebuilds from scratch.

Start the server in one terminal. It prints a banner followed by its PID.

```sh
./server
```

In a second terminal, run the client with that PID and the message as one argument. Replace `12345` with the PID printed by the server.

```sh
./client 12345 "Hello, world!"
```

The server prints `Hello, world!` without adding a newline. The client prints its own PID and exits once the last bit is acknowledged. Press Ctrl+C to stop the server.

Run without exactly two arguments, the client prints its usage line.

```sh
./client
```
