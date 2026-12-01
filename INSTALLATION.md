# Inn-Book Server Installation

This guide describes how to install and manage the Inn-Book Server on Linux.

## Requirements

- Linux server with root or sudo access
- Internet connection
- systemd
- Sufficient disk space for the database and application files

## Installation

Download and run the official installation script:

```bash
wget https://inn-book.com/download_program/server/linux/innbook.sh -O innbook.sh
chmod +x innbook.sh
sudo ./innbook.sh --i
```

The installer automatically downloads the required components and configures the Inn-Book system service.

## Service Management

Check service status:

```bash
sudo systemctl status innbook
```

Start the server:

```bash
sudo systemctl start innbook
```

Stop the server:

```bash
sudo systemctl stop innbook
```

Restart the server:

```bash
sudo systemctl restart innbook
```

Enable automatic startup:

```bash
sudo systemctl enable innbook
```

## Updating

Run the official update command:

```bash
sudo /etc/innbook/innbook.sh --u
```

## Uninstallation

The installer supports removing Inn-Book Server:

```bash
sudo /etc/innbook/innbook.sh --dell
```

**Warning:** Uninstallation removes the `/etc/innbook` directory and its contents. Back up your database and other important data before proceeding.

## Documentation

For detailed installation instructions and additional information:

- [Official Installation Guide](https://wiki.inn-book.com/ru/install)
- [Inn-Book Website](https://inn-book.com)
- [Inn-Book Distribution](https://github.com/innbook-platform/innbook-distribution)

## Support

For assistance, please refer to the official Inn-Book documentation.
