# Basic and Advanced Usage

`comchan` is a very powerful tool depending on how it is used. 

## `comchan` flags 

Here are the flags for `comchan` (As of `v0.16.0`). Below the standard help output, you will find a detailed explanation of what each flag does and how it affects your workflow.

```text
Blazingly Fast Minimal Serial Monitor with Plotting

Usage: comchan [OPTIONS]

Options:
      --completions <COMPLETIONS>     Generate Shell completions [possible values: bash, zsh, fish, elvish, power-shell, nu]
  -p, --port <PORT>...                Serial port(s) to connect to
  -r, --baud <BAUD>                   Baud Rate of the Serial Monitor
  -d, --data-bits <DATA_BITS>         
  -s, --stop-bits <STOP_BITS>         
      --parity <PARITY>               
      --flow-control <FLOW_CONTROL>   
  -t, --timeout <TIMEOUT_MS>          
      --reset-delay <RESET_DELAY_MS>  
  -l, --log <LOG_FILE>                Log Serial data into a file
      --list-ports                    List all available ports
      --auto                          Auto-detect USB serial port
  -v, --verbose                       
      --plot                          Launch the serial plotter
      --tui                           Launch the serial monitor in a scrollable TUI
      --plot-points <PLOT_POINTS>     
  -c, --config <CONFIG_FILE>          Path to config file
      --generate-config               
      --zephyr                        Enables Zephyr Shell mode
      --export-limit <EXPORT_LIMIT>   Max points to keep in memory for export per sensor
      --plot-title <PLOT_TITLE>       Set the plot title for the exported SVG file
      --simulate                      Simulate Serial Data with no need for hardware (Use for testing ComChan)
      --csv <CSV_FILE>                Export numeric data to a CSV file while streaming serial data
      --replay <REPLAY_FILE>          Replay a previous session from its *.log or *.csv file
  -x, --hex                           Display incoming serial data in hex dump format
      --hex-pretty                    Display incoming serial data in a clean, buffered hex-dump format
      --obj <OBJ_FILE>                Path to .obj file
      --braille <BRAILLE>             Select a built-in Braille 3D model (cube, tetrahedron, octahedron) or provide a path to a custom .wrfm file
      --chart <TYPE>                  2D chart type for the plotter: line (default), bar, scatter, hist
      --dark                          Exports the plot in Dark Mode
      --rtt                           View RTT logs
      --elf <ELF>                     The Path to the compiled .elf file
      --chip <CHIP>                   Chip name for probe-rs
      --ble                           Scan and connect to a BLE device for telemetry streaming
      --script <SCRIPT>               Path to a script (.rhai) run on every received line
  -h, --help                          Print help
  -V, --version                       Print version
```

---

## Detailed Flag Explanations

### `--completions <COMPLETIONS>`
Generates native tab-autocomplete scripts for your preferred shell. Supported shells include `bash`, `zsh`, `fish`, `elvish`, `power-shell`, and `nu`. You typically pipe the output of this command into your shell's configuration file (e.g., `comchan --completions zsh > ~/.zshrc`).

### `-p, --port <PORT>`
Specifies the exact physical or virtual serial port you want to connect to. On Linux/macOS, this usually looks like `/dev/ttyUSB0` or `/dev/ttyACM0`. On Windows, it will be a COM port like `COM3`. 

As of [`v0.12.0`](https://github.com/Vaishnav-Sabari-Girish/ComChan/releases/tag/v0.12.0), you can now view the output of 2 ports side-by-side

```bash
comchan --p /dev/ttyACM0 /dev/ttyACM1 -r 115200
```

### `-r, --baud <BAUD>`
Sets the communication speed (baud rate) of the serial monitor. This must exactly match the baud rate configured on your connected embedded device (e.g., `9600`, `115200`). If omitted, `comchan` generally defaults to 9600.

### `-d, --data-bits <DATA_BITS>`
Configures the number of data bits in each transmitted character frame. For the vast majority of serial communications, this is set to `8`.

### `-s, --stop-bits <STOP_BITS>`
Sets the number of stop bits used to signal the end of a data packet. This is typically set to `1` or `2` depending on your hardware requirements.

### `--parity <PARITY>`
Configures the error-checking parity bit. Accepted values are usually `none`, `even`, or `odd`.

### `--flow-control <FLOW_CONTROL>`
Defines the flow control method to prevent data loss if the sender is transmitting faster than the receiver can process. Options typically include `none`, `software` (XON/XOFF), or `hardware` (RTS/CTS).

### `-t, --timeout <TIMEOUT_MS>`
Determines the timeout threshold in milliseconds. This sets how long `comchan` will wait for incoming data before determining the read operation has timed out.

### `--reset-delay <RESET_DELAY_MS>`
Adds an artificial delay (in milliseconds) when connecting or reconnecting to a board. This is highly useful for microcontrollers that reboot upon serial connection and need a moment before they start transmitting data.

### `-l, --log <LOG_FILE>`
Records raw incoming serial data directly into a specified file (e.g., `test.log`). This runs seamlessly in the background while you monitor the data in the terminal.

### `--list-ports`
A simple utility flag that scans your system and prints out a list of all currently available serial ports. The program exits immediately after listing them.

### `--auto`
Tells `comchan` to bypass the need for `-p` and automatically find and connect to an active USB serial device. This is perfect for quick plug-and-play workflows. 

### `-v, --verbose`
Enables verbose output mode. When active, `comchan` provides detailed information about the serial connection status and injects accurate local timestamps into the data stream.

### `--plot`
Transforms the standard text monitor into a real-time, terminal-based 2D Serial Plotter. It visualizes multi-channel sensor values with automatic legends. You can seamlessly hot-swap back and forth between the text monitor and the plotter by pressing `Ctrl+P` without dropping your connection.

### `--plot-points <PLOT_POINTS>`
Dictates the maximum number of data points visible on the plotter's X-axis at any single moment. Adjusting this allows you to zoom in on recent data or zoom out to see broader trends.

### `-c, --config <CONFIG_FILE>`
Loads parameters from a specified `.toml` configuration file, allowing you to bypass typing out long strings of command-line flags every time you launch the tool.

### `--generate-config`
Automatically generates a default `comchan.toml` configuration file in your system's designated config directory (e.g., `~/.config/comchan/` on Linux/macOS or `%APPDATA%\comchan\` on Windows).

### `--zephyr`
Enables a dedicated formatting mode optimized specifically for the Zephyr RTOS interactive shell, ensuring clean prompts and accurate line handling.

### `--export-limit <EXPORT_LIMIT>`
When using the Plotter's SVG export feature (`Ctrl+S`), this flag sets a hard limit on how many data points are kept in memory per sensor. This acts as a safety measure to prevent massive memory bloat during hours-long logging sessions.

### `--plot-title <PLOT_TITLE>`
Assigns a custom, human-readable title to the top of your exported SVG plot. 

### `--simulate`
Boots `comchan` using an internal mock data generator instead of looking for physical hardware. This is highly recommended for testing out the UI, Plotter, 3D Dashboard, or CSV logging features safely before connecting a real microcontroller.

### `--csv <CSV_FILE>`
An on-the-fly parsing tool that extracts numeric sensor data from the serial stream and continuously writes it into a clean, multi-column `.csv` file. This works perfectly alongside both standard and plotter modes.

### `--replay <REPLAY_FILE>`
Allows you to play back a previously recorded session natively to analyze anomalies without needing physical hardware. While you can load `.csv` files, `.log` files are preferred as they preserve header and label integrity.

### `-x, --hex`
Switches the serial monitor into raw hex dump mode. Instead of ASCII text, it prints the incoming fragmented binary bytes exactly as they arrive on the bus. Highly useful for debugging industrial protocols like Modbus RTU or corrupted data lines.

### `--hex-pretty`
A cleaner, buffered version of the hex dump. It holds the incoming raw binary data and prints it out in perfectly aligned, 16-byte frames for easier visual analysis.

### `--obj <OBJ_FILE>`
When utilizing the GPU-Accelerated 3D Telemetry dashboard (compiled with `--features ratty` and running in the Ratty terminal), this flag injects your own custom `.obj` 3D model into the rendering pipeline rather than using the default cube.

### `--braille <BRAILLE>`
When running the standard CPU Braille wireframe 3D engine, this flag allows you to change the rendered shape. You can select built-in models (`cube`, `tetrahedron`, `octahedron`) or provide a direct path to your own custom `.wrfm` wireframe file.

### `--dark`
Forces the SVG plot export (triggered via `Ctrl+S` in plotter mode) to render using Dark Mode styling instead of the default Light Mode.

### `--rtt`
Bypasses physical UART serial ports entirely. This enables `comchan` to stream zero-latency logs directly from your microcontroller's memory via SWD using `probe-rs`. It supports instant attachment, survives target resets, and perfectly recreates `defmt` colored output.

### `--elf <ELF>`
Used in conjunction with `--rtt`. Specifies the path to your compiled firmware `.elf` file, which `comchan` needs to accurately decode compressed `defmt` logs from the target.

### `--chip <CHIP>`
Used in conjunction with `--rtt`. Specifies the exact target MCU name (e.g., `nRF52840_xxAA`) so the underlying `probe-rs` debugger knows how to interface with the hardware.

### `--ble`
Use when the user wants to connect to a BLE device to view it's logs. It bypasses the serial port detection, making the connection almost instantaneous.

### `-h, --help`
Prints the standard help menu with all available flags and options.

### `-V, --version`
Prints the current installed version of `comchan`.

### `--script`
Loads the `.rhai` script to use with the current session.
