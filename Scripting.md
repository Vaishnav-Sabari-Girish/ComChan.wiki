# Scripting

ComChan supports scripting, allowing you to interact with incoming serial data programmatically without modifying or recompiling the application.

Scripts can be used to parse custom protocols, extract telemetry, transform incoming values, automate responses and interact with ComChan's built-in plotting and logging functionality.

The scripting system is designed to support multiple scripting languages, with each language providing its own runtime and syntax while exposing ComChan's functionality through a common interface.

Currently, ComChan supports [Rhai](https://rhai.rs).


## Supported Languages

| Language | Status | Feature |
|---|---|---|
| [Rhai](https://rhai.rs) | Available | `rhai` |
| [Lua](https://www.lua.org/) | Planned | TBD |

Each scripting language has its own installation requirements, syntax and runtime-specific functionality. Refer to the corresponding section below for details.


# Rhai

[Rhai](https://rhai.rs) is an embedded scripting language for Rust. It provides a lightweight scripting environment with syntax similar to Rust and JavaScript.

ComChan uses Rhai to execute user-defined scripts whenever a complete line of serial data is received.

This allows you to build custom data-processing pipelines, extract sensor values, trigger events and send commands back to your microcontroller.

## Installation

Rhai support is optional and must be enabled during compilation.

### Using Cargo

```bash
cargo install comchan --features rhai
```

To install ComChan with all available features:

```bash
cargo install comchan --all-features
```

### From Source

```bash
git clone https://github.com/Vaishnav-Sabari-Girish/ComChan.git
cd ComChan

cargo install --path . --features rhai
```

## Getting Started

To execute a Rhai script, use the `--script` argument.

```bash
comchan -p /dev/ttyUSB0 -r 115200 --script telemetry.rhai
```

You can also combine scripting with the serial plotter:

```bash
comchan -p /dev/ttyUSB0 -r 115200 --plot --script telemetry.rhai
```

### Testing Without Hardware

You don't need a physical microcontroller to experiment with scripting.

ComChan's simulation mode generates mock serial data, allowing you to test your scripts without connecting to hardware.

```bash
comchan --simulate --plot --script examples/scripting/telemetry.rhai
```

This is particularly useful when developing and debugging custom telemetry parsers.


## Writing Your First Script

A Rhai script must implement an `on_serial(line)` function. ComChan invokes this function whenever it receives a complete line of serial data.

Consider a device that continuously transmits temperature readings in the following format:

```text
Temperature:25.4
Temperature:26.1
Temperature:42.7
```

We can extract the temperature, plot it and automatically activate a cooling fan when the temperature exceeds a threshold.

Create a file named `telemetry.rhai`:

```rust
fn on_serial(line) {
    if !line.starts_with("Temperature:") {
        return;
    }

    let raw = line.split(":")[1];
    let temp = parse_float(raw.trim());

    comchan::plot("temp_c", temp);

    if temp > 40.0 {
        comchan::log("too hot: " + temp);
        comchan::write("FAN:ON\n");
    }
}
```

Run the script:

```bash
comchan -p /dev/ttyUSB0 -r 115200 --plot --script telemetry.rhai
```

Whenever a temperature reading exceeds 40°C, ComChan will:

1. Extract the temperature value.
2. Add it to the `temp_c` plot series.
3. Print a warning message.
4. Send `FAN:ON` back to the connected device.

Notice that you can interact with ComChan directly from the script without implementing your own serial communication or plotting logic.


## Script Lifecycle

ComChan provides two callback functions for interacting with the serial data stream.

### `on_serial(line)`

**Required**

```rust
fn on_serial(line) {
    // Process incoming serial data
}
```

This function is invoked for every complete line received by ComChan.

- Receives the incoming line as a string.
- ANSI escape sequences are stripped before the line is passed to the script.
- Can be used to parse, transform and process incoming data.
- Can interact with ComChan through its exposed scripting API.

### `on_start()`

**Optional**

```rust
fn on_start() {
    comchan::log("Telemetry script started!");
}
```

Called once after the script has been successfully loaded.

This is useful for initializing script state, printing startup information or performing other initialization tasks.


## ComChan Scripting API

ComChan exposes a small collection of functions to Rhai scripts through the `comchan` module.

### `comchan::log(message)`

Prints a message to the ComChan output.

```rust
comchan::log("Device connected");
```

Messages are also written to the log file when the `--log` argument is used.

### `comchan::write(data)`

Transmits raw text to the connected serial device.

```rust
comchan::write("LED:ON\n");
```

The function sends the supplied data as-is. Newline characters must be included manually if the receiving device expects them.

This can be used to implement automated responses, command protocols and device control.

### `comchan::plot(name, value)`

Adds a numeric value to a named plot series.

```rust
comchan::plot("temperature", 25.4);
comchan::plot("humidity", 60.2);
```

Values are associated with their respective series names, allowing multiple telemetry channels to be tracked independently.

**Note:** In normal monitor mode, plotted values are only written to the CSV output when `--csv` is enabled. The CSV columns are determined by the first row written.

For the full interactive plotting experience, use ComChan with `--plot`.


## Persistent Script State

Rhai scripts can maintain state between successive `on_serial()` calls using the built-in `this` map.

Unlike local variables, values stored in `this` persist across callback invocations.

For example, you can use it to maintain a running counter:

```rust
fn on_start() {
    this.counter = 0;
}

fn on_serial(line) {
    this.counter += 1;

    comchan::log("Received line: " + this.counter);
}
```

This is useful for:

- Maintaining running counters.
- Tracking previous sensor readings.
- Implementing simple state machines.
- Detecting changes between consecutive measurements.
- Maintaining protocol state.


## Error Handling and Examples

For more advanced usage, including error handling and persistent state management, refer to the examples provided in the ComChan repository.

**Example scripts:**

- [`telemetry.rhai`](https://github.com/Vaishnav-Sabari-Girish/ComChan/blob/main/examples/scripting/telemetry.rhai) – Temperature telemetry processing.
- [`examples/scripting/`](https://github.com/Vaishnav-Sabari-Girish/ComChan/tree/main/examples/scripting) – Additional scripting examples.


## Execution Limits and Compatibility

Scripts execute within a restricted runtime environment to prevent runaway scripts from affecting ComChan.

### Operation Limit

Each script invocation is limited to **1,000,000 operations**.

This prevents scripts containing excessively expensive computations or infinite loops from consuming unlimited execution time and potentially freezing ComChan.

### Supported Modes

| Mode | Scripting Support |
|---|---|
| Normal Serial Monitor | Yes |
| Serial Plotter (`--plot`) | Yes |
| Simulation (`--simulate`) | Yes |
| Scrollable TUI (`--tui`) | No |
| Dual-Port Mode | No |

**Additional notes:**

- Scripts are executed for every complete incoming line.
- ANSI escape sequences are removed before lines reach the script.
- In normal monitor mode, `comchan::plot()` values are only exported through CSV when `--csv` is enabled.
- CSV columns are fixed according to the first row written.
- The scripting interface is currently limited to the supported serial and simulation workflows.


# Future Language Support

ComChan's scripting architecture is intended to accommodate additional scripting languages.

Lua is a potential future addition, providing another option for users who prefer Lua's syntax and ecosystem.

The goal is to maintain a consistent ComChan API across scripting languages wherever possible, so that functionality such as logging, serial transmission and plotting remains familiar regardless of the underlying scripting runtime.

Language-specific documentation will be added here as additional runtimes become available.
