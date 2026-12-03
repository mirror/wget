# Wget Modernized

An experimental enhancement to GNU Wget introducing a modern download progress display.

## Features

- Modern single-line download progress display
- Unicode progress bar
- ASCII fallback mode
- Download percentage
- Downloaded and total size
- Download speed
- Estimated time remaining (ETA)

## Usage

```bash
wget --progress=modern URL
```

Use ASCII progress characters:

```bash
wget --progress=modern:ascii URL
```

## Compatibility

The existing `dot` and `bar` progress displays are preserved. The default progress display remains unchanged.

## Status

Experimental development. Contributions and feedback are welcome.
Email: arash50.mine@gmail.com
