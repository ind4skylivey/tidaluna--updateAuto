# Tidaluna Auto-Update Script

A bash script for automating the Tidaluna application updates. This script provides a convenient way to keep Tidaluna up-to-date with a simple alias command.

## Features

- Automatic update checking and downloading
- Optional force update flag to bypass cached versions
- Simple command-line interface
- Error handling and status reporting

## Usage

### Basic Update
```bash
tu
```

### Force Update
```bash
tu-force
```

## Requirements

- Bash shell
- curl or wget
- Internet connection
- Write permissions in the Tidaluna installation directory

## Installation

Add the aliases to your shell configuration file (e.g., `.bashrc` or `.zshrc`):

```bash
alias tu='"/media/il1v3y/HD2/Scripts & Tools/tidaluna-update"'
alias tu-force='"/media/il1v3y/HD2/Scripts & Tools/tidaluna-update" --force'
```

Then reload your shell configuration:
```bash
source ~/.bashrc  # or source ~/.zshrc
```

## How It Works

1. Checks for the latest available version of Tidaluna
2. Downloads the update if a new version is available
3. Installs the update silently in the background
4. Reports the update status to the terminal

## Force Update

Use `tu-force` when you want to force an update even if the script thinks the latest version is already installed. This is useful after:
- Major version updates
- Bug fixes requiring immediate deployment
- Manual installation of Tidaluna

## Troubleshooting

### Update fails
- Check your internet connection
- Verify write permissions for the installation directory
- Run the script with sudo if needed: `sudo tu`

### Script not found
- Ensure the aliases are properly configured in your shell
- Check the file permissions: `chmod +x tidaluna-update`

## License

MIT License

## Contributing

Feel free to submit issues and enhancement requests!
