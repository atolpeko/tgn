# tgn

A Telegram notification tool.

## Requirements

Linux or macOS, with:

- CMake ≥ 3.21 and a C++17 compiler: GCC ≥ 11 or Clang ≥ 14.
- libcurl ≥ 7.68 with headers.
- CLI11 ≥ 2.1.

```bash
sudo pacman -S --needed base-devel cmake curl cli11            # Arch
sudo dnf install gcc-c++ cmake libcurl-devel cli11-devel       # Fedora/RHEL
sudo apt install g++ cmake libcurl4-openssl-dev libcli11-dev   # Debian/Ubuntu
brew install cmake curl cli11                                  # macOS
```

## Build

```bash
cmake -S . -B build
cmake --build build -j
./build/tgn --version
```

### Install

```bash
cmake --install build --prefix "$HOME/.local"
```

## Usage

```
tgn [options] <message>              # send <message>
tgn [options] -m <message>           # send <message>, as an option
tgn [options] -w <pid> -m <message>  # send after process <pid> exits
<command> | tgn [options]            # piping
tgn [options] -- -                   # read the message from stdin
```

All text is UTF-8, the length limit is Telegram's: **4096 UTF-16
code units**.

The message comes from `-m`, the positional argument, or stdin when the
argument is `-` or absent and stdin is not a terminal. Trailing newlines
are stripped either way. An empty message, invalid UTF-8, or text over the
limit is a usage error and nothing is sent.

### Options

| Option | Environment | Meaning |
| --- | --- | --- |
| `-T, --token` | `TGN_TOKEN` | Bot token from @BotFather |
| `-C, --chat-id` | `TGN_CHAT_ID` | Target chat ID |
| `-m, --message` | | Message text; alternative to the positional argument |
| `-w, --watch` | | Wait for this process ID to exit, then send |
| `--watch-timeout` | | Stop waiting after this many seconds (needs `--watch`) |
| `-h, --help` | | Print help and exit |
| `-V, --version` | | Print version and exit |

Command-line values take precedence over the environment.

> `--token` is visible in `ps` and in your shell history. Prefer `TGN_TOKEN`.

### Examples

```bash
export TGN_TOKEN=123456:ABC... TGN_CHAT_ID=1234...

tgn "backup finished"
mvn clean deploy && tgn "build ok" || tgn "build FAILED"
backup.sh & tgn -w $! -m "backup finished"
tgn -w 303218 -m "Server down!"
df -h / | tgn                    
```

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | message sent |
| 1 | usage error: bad arguments, empty message, invalid UTF-8, message over the limit, or the Bot API rejected the message |
| 2 | missing bot token or chat ID, the Bot API rejected them, or the watch could not be started or timed out |
| 3 | the request failed: network, timeout, rate limit, or server error |

Failures print the reason the Bot API returned.


