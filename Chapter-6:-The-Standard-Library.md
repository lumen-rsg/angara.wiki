Angara comes with a powerful and growing standard library that provides essential functionality for building real-world applications. These modules are implemented as high-performance, native C libraries that expose a clean and idiomatic Angara API.

To use any of these modules, you simply `attach` it by its logical name.

```angara
// Import the file system and advanced string modules.
attach fs;
attach adv_string;

let content = fs.read_file("/etc/hostname");
let padded = adv_string.pad_end(content, 20, " ");
```

### 6.1. `io` - Standard Input/Output

The `io` module provides fundamental functions for interacting with the standard input, output, and error streams.

**Functions:**
*   `write(stream as i64, content as string) -> nil`
    Writes `content` to a specific stream. `1` for standard output, `2` for standard error.
*   `println(stream as i64, content as string) -> nil`
    Same as `write`, but appends a newline character.
*   `flush(stream as i64) -> nil`
    Flushes the output buffer of the specified stream.
*   `read_line() -> string`
    Reads a single line of text from standard input.
*   `read_all() -> string`
    Reads from standard input until the end of the stream is reached.

### 6.2. `fs` - File System

The `fs` module contains functions for interacting with the file system, such as reading and writing files and managing directories.

**Functions:**
*   `read_file(path as string) -> string`
*   `write_file(path as string, content as string) -> nil`
*   `remove_file(path as string) -> nil`
*   `create_dir(path as string) -> nil`
*   `remove_dir(path as string) -> nil`
*   `rename_path(old_path as string, new_path as string) -> nil`
*   `create_symlink(target as string, link_path as string) -> nil`
*   `create_hardlink(old_path as string, new_path as string) -> nil`
*   `exists(path as string) -> bool`
*   `is_file(path as string) -> bool`
*   `is_dir(path as string) -> bool`
*   `is_symlink(path as string) -> bool`

### 6.3. `adv_string` - Advanced String Manipulation

This module provides common string utilities that are not built into the core `string` type.

**Functions:**
*   `get(base as string, index as i64) -> string`
    Returns the character at the given index.
*   `substring(base as string, start as i64, length as i64) -> string`
    Extracts a portion of the string.
*   `is_digit(s as string) -> bool`
    Returns true if the string contains only numeric digits.
*   `is_whitespace(s as string) -> bool`
    Returns true if the string contains only whitespace characters.
*   `pad_end(base as string, length as i64, pad_char as string) -> string`
    Pads the end of the string with `pad_char` until it reaches `length`.

### 6.4. `path` - Path Manipulation

The `path` module provides utilities for working with file system paths in a cross-platform way.

**Functions:**
*   `join(part1 as string, ...) -> string`
    Joins multiple path components with the correct directory separator. (This function is variadic).
*   `basename(p as string) -> string`
    Returns the last component of a path (e.g., `/etc/hostname` -> `hostname`).
*   `dirname(p as string) -> string`
    Returns the directory part of a path (e.g., `/etc/hostname` -> `/etc`).
*   `extension(p as string) -> string`
    Returns the file extension of a path (e.g., `archive.zip` -> `.zip`).

### 6.5. `time` - Time and Measurement

The `time` module provides functions for getting the current time, sleeping, and performance measurement.

**Classes:**
*   `Stopwatch`
    A class for measuring time intervals.
    *   **Constructor:** `time.Stopwatch() -> Stopwatch`
    *   **Methods:**
        *   `elapsed(this) -> f64`: Returns the time in seconds since creation or the last reset.
        *   `reset(this) -> nil`: Resets the stopwatch's start time to now.

**Functions:**
*   `now() -> f64`
    Returns the current system time as a Unix timestamp (seconds since epoch).
*   `sleep(seconds as f64) -> nil`
    Pauses program execution for a given duration.
*   `format_iso(timestamp as f64) -> string`
    Formats a Unix timestamp into an ISO 8601 string (e.g., `YYYY-MM-DDTHH:MM:SSZ`).

### 6.6. `http` - HTTP Client

The `http` module provides a simple way to make HTTP requests.

**Functions:**
*   `request(options as record) -> any`
    Makes an HTTP request. The `options` record should define the `url`, `method`, `headers`, and `body`. The return value is the response body, typically a `string` or `record` (if the response is JSON).

### 6.7. `websocket` - WebSocket Client and Server

This module provides classes for building WebSocket applications.

**Classes:**
*   `WebSocket`
    Represents a single client connection.
    *   **Methods:**
        *   `send(this, message as string) -> nil`
        *   `close(this) -> nil`
        *   `service(this) -> nil`: Services the connection (must be called in a loop).
        *   `is_open(this) -> bool`
*   `Server`
    Represents a WebSocket server.
    *   **Methods:**
        *   `service(this) -> nil`: Services all server connections (must be called in a loop).

**Functions:**
*   `connect(url as string, callbacks as record) -> WebSocket`
    Creates a new client connection. The `callbacks` record must sign the `WebSocketCallbacks` contract.
*   `createServer(port as i64, callbacks as record) -> Server`
    Creates a new server. The `callbacks` record must sign the `WebSocketServerCallbacks` contract.

### 6.8. `amqp` - AMQP (RabbitMQ) Client

The `amqp` module provides an interface for interacting with an AMQP message broker like RabbitMQ.

**Classes:**
*   `Connection`
    Represents a connection to the broker.
    *   **Methods:**
        *   `channel(this) -> Channel`: Opens a new channel on the connection.
        *   `close(this) -> nil`
*   `Channel`
    A multiplexed channel on a connection for performing AMQP operations.
    *   **Methods:**
        *   `queue_declare(this, queue_name as string, passive as bool, durable as bool, exclusive as bool?) -> nil`
        *   `publish(this, exchange as string, routing_key as string, message as string) -> nil`
        *   `consume(this, queue_name as string, timeout_ms as i64?) -> record?`: Consumes one message. Returns `nil` on timeout, or a record that signs the `AmqpMessage` contract.
        *   `ack(this, delivery_tag as i64) -> nil`: Acknowledges a message.
        *   `close(this) -> nil`

**Functions:**
*   `connect(uri as string) -> Connection`
    Connects to an AMQP broker (e.g., `amqp://guest:guest@localhost:5672/`).