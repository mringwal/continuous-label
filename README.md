# CLI tools for Continuous Label Printer

Using label printers with continuous label rolls, e.g. Brother QL 700, have a unique usablity issue: the general concept of a fixed paper size doesn't make sense. While the width is fixed, the length can and should be adjusted for whatever is printed.

As an alternative to vendor-provided UI label editors, this project provides two tools to create and print custom labels with ease.

The tool `create-label.py` allows to enter a multi-line label and create a preview. If the preview looks good, it can be either saved to a PDF or printed directly. The rendering code automatically reduces the font size until each line fits without clipping. Optionally, each line can be resized individually.

When text is supplied on the command line, the label is saved to `label.pdf` and sent directly to the configured printer without opening Preview. Use `--dry-run` to show the print command without printing, or `--output` to choose a different PDF path.

Use `--font` to choose the label font. It accepts a path to a font file or a built-in ReportLab font name, such as `Helvetica`. On macOS, it also accepts an installed font family or face name, such as `Marker Felt`:

```sh
./create-label.sh --font Helvetica "Shipping label"
./create-label.sh --font /path/to/MyFont.ttf "Shipping label"
./create-label.sh --font "Marker Felt" "Shipping label"
```

Text is centered by default. Use `--align left` to align each line with the left margin:

```sh
./create-label.sh --align left $'First line\nSecond line'
```

A saved PDF can be printed with the tool `print-pdf.py` at a later time.


## Installation

The tools are written in Python and require additional packages.

Please use the Python package manager of choice to install:
- pypdf
- reportlab
- prompt_toolkit


### Installation using Python venv module

To use the built-in Python virtual environment:
- `python -m venv venv`
- `source venv/bin/activate`
- `pip3 install -r requirements.txt`

It's sufficient to activate the virtual environment later.


## Configuration

Before you can use the tools, please specify the PRINTER_NAME and the LABEL_WIDTH_MM in the configuration file `config.py`.

### Share a Brother QL-700 from Linux

On a Linux Mint server, connect the printer over USB and install CUPS, the open-source P-touch driver, and Avahi for network discovery:

```sh
sudo apt update
sudo apt install cups printer-driver-ptouch avahi-daemon
sudo systemctl enable --now cups avahi-daemon
```

Check that CUPS sees the printer and offers a QL-700 driver. Version 1.7 or later of `printer-driver-ptouch` includes QL-700 support.

```sh
sudo lpinfo -v
lpinfo -m | grep -i 'QL-700'
```

Add the USB printer through the Linux printer settings or the CUPS interface at `http://localhost:631`, selecting **Brother QL-700 Foomatic/ptouch-ql**. The following examples assume the queue is named `Brother_QL_700`; check its name with `lpstat -p`.

Choose 62 mm continuous tape in the printer settings. Verify local printing with a small label before sharing the queue, rather than using the CUPS test page. If using `create-label.py` on Linux, pass `--font Helvetica` or the path to a TrueType font; its default Arial lookup checks macOS font paths.

Enable sharing and publish the queue on the local network:

```sh
sudo cupsctl --share-printers
sudo lpadmin -p Brother_QL_700 -o printer-is-shared=true
```

The server's firewall must allow local clients to reach TCP port 631. Avahi uses UDP port 5353 for automatic discovery. The printer must be powered on and its Linux queue enabled; check with `lpstat -t` and, if necessary, run `sudo cupsenable Brother_QL_700` on the server.

### Add the shared printer on macOS

The Mac may choose a generic sheet-printer driver when adding the shared queue in System Settings. Create an IPP Everywhere queue in Terminal instead, substituting the Linux server's address and queue name if different:

```sh
sudo lpadmin -p Brother_QL_700 -E \
  -v ipp://192.168.3.2/printers/Brother_QL_700 \
  -m everywhere
```

This uses plain IPP on the local network and avoids certificate issues with an IPPS queue. Set `PRINTER_NAME = "Brother_QL_700"` in the Mac's `config.py`, then check that the queue exposes 62 mm tape and custom sizes:

```sh
lpstat -t
lpoptions -p Brother_QL_700 -l
./create-label.sh --dry-run "Test"
```

Remove `--dry-run` to print a short test label. If the Linux server uses a different address, update the URI in the `lpadmin` command.


## Technical Background

The main issue with continous paper is that there's no fixed paper size, which requires to manually provide the paper size as an optional argument to the lp (lineprint) command line tool. The `print-pdf.py` uses the height of the specified PDF and provides it.

