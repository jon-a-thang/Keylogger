# Linux Keylogger

A lightweight C-based keylogger for Linux systems that captures and logs keystrokes using the Linux input event interface.

## ⚠️ Important Security Notice

**This software is intended for educational and legitimate security research purposes only.** 

- ✅ **Legal uses**: System monitoring, security research, parental controls on your own devices
- ❌ **Illegal uses**: Unauthorized monitoring of other users, malicious data collection, privacy violations

**By using this software, you acknowledge that:**
- You have explicit permission to monitor the target system
- You understand the legal implications in your jurisdiction  
- You will not use this for malicious purposes
- You are responsible for compliance with all applicable laws and regulations

## Features

- **Low-level keystroke capture** using Linux input events (`/dev/input/event*`)
- **Comprehensive key mapping** including special keys, function keys, and multimedia keys
- **Stealth operation** with configurable log file location
- **Systemd service integration** for persistent operation
- **Minimal resource footprint** written in pure C

## System Requirements

- **Operating System**: Linux (kernel 2.6+)
- **Compiler**: GCC
- **Privileges**: Root access required for input device access
- **Dependencies**: 
  - `linux/input.h` - Linux input subsystem headers
  - `sys/stat.h` - File status headers

## Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd Keylogger
```

### 2. Build the Keylogger
```bash
make
```

### 3. Identify Your Keyboard Input Device
Before running, you need to identify which input event corresponds to your keyboard:

```bash
# List all input devices
cat /proc/bus/input/devices | grep -A 5 -B 5 keyboard

# List input event files
ls -l /dev/input/
```

### 4. Configure the Input Device
Edit `keylog.c` line 23 to match your keyboard's event file:
```c
// Change 'event1' to your keyboard's event number
int file_d = open("/dev/input/event1", O_RDONLY);
```

Then rebuild:
```bash
make clean && make
```

## Usage

### Manual Execution
```bash
# Run with root privileges
sudo ./key
```

### Systemd Service Installation
For persistent operation across reboots:

```bash
# Make sure the project is in ~/Desktop/Keylogger/
sudo ./startsystemd.sh
```

This will:
- Copy the executable to `/usr/bin/runkeylog`
- Create a systemd service file
- Start and enable the service

### Service Management
```bash
# Check service status
sudo systemctl status runkeylog.service

# Stop the service
sudo systemctl stop runkeylog.service

# Disable the service
sudo systemctl disable runkeylog.service

# Remove the service
sudo systemctl stop runkeylog.service
sudo systemctl disable runkeylog.service
sudo rm /lib/systemd/system/runkeylog.service
sudo rm /usr/bin/runkeylog
```

## Configuration

### Log File Location
By default, keystrokes are logged to `/tmp/.X0-lock`. To change this:

1. Edit the `LOGFILE` definition in `keylog.c`:
```c
#define LOGFILE "/path/to/your/logfile"
```

2. Rebuild the program:
```bash
make clean && make
```

### Key Mapping
The program includes a comprehensive key mapping array that translates Linux key codes to readable strings. Special keys are enclosed in spaces (e.g., ` ENTER `, ` BACKSPACE `).

## File Structure

```
.
├── keylog.c           # Main keylogger source code
├── Makefile          # Build configuration
├── startsystemd.sh   # Systemd service setup script
├── LICENSE           # MIT License
└── README.md         # This file
```

## Technical Details

### How It Works
1. **Input Event Monitoring**: Opens `/dev/input/eventX` to read raw input events
2. **Key Event Filtering**: Filters for key release events (`EV_KEY` type with value `0`)
3. **Key Code Translation**: Maps Linux key codes to human-readable strings
4. **Logging**: Appends translated keystrokes to the specified log file

### Key Event Types
- `0` - Key release (logged)
- `1` - Key press (ignored to avoid duplicates)
- `2` - Key autorepeat (ignored)

## Troubleshooting

### Common Issues

**Permission Denied**
```bash
# Ensure you're running with root privileges
sudo ./key
```

**No Keystrokes Captured**
- Verify the correct input event device
- Check if your keyboard uses a different event number
- Ensure the input device file exists and is readable

**Service Won't Start**
- Check that the executable path is correct in the service file
- Verify systemd service file syntax
- Check system logs: `sudo journalctl -u runkeylog.service`

### Debugging
```bash
# Monitor input events directly
sudo cat /dev/input/event1

# Check if the log file is being written
sudo tail -f /tmp/.X0-lock
```

## Security Considerations

- **Root Access**: Requires root privileges to access input devices
- **Log File Security**: Ensure log files are properly secured and encrypted
- **Network Security**: This implementation logs locally only
- **Detection**: Can be detected by security software and system administrators

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Legal Disclaimer

This software is provided for educational and research purposes. Users are responsible for ensuring compliance with all applicable laws and regulations. The authors are not responsible for any misuse of this software.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

**Jonathan Jang** - [GitHub](https://github.com/jwj3767)

## Acknowledgments

- Linux kernel input subsystem documentation
- Linux input event codes reference
- Systemd service management documentation

---

**Remember**: Always use responsibly and legally. Unauthorized monitoring of computer systems may violate local, state, and federal laws.
