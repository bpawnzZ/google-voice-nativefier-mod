# Google Voice Nativefier - Arch Linux Package

A native desktop application wrapper for Google Voice built with Nativefier and packaged for Arch Linux.

## 📋 Overview

This package provides a desktop application wrapper for Google Voice using [Nativefier](https://github.com/nativefier/nativefier), allowing you to use Google Voice as a standalone desktop application on Arch Linux.

## ✨ Features

- **Native Desktop Experience**: Runs Google Voice as a standalone desktop application
- **System Integration**: Desktop entry, application icon, and proper binary installation
- **Enhanced User Agent**: Uses Firefox user agent for better compatibility
- **Notification Counter**: Shows unread message count in dock/taskbar
- **Internal URL Handling**: Proper handling of Google domains for seamless navigation
- **Hardware Acceleration**: Optimized for video calls with WebRTC support

## 📦 Installation

### From AUR (Arch User Repository)

```bash
# Using yay (recommended)
yay -S google-voice-nativefier

# Using paru
paru -S google-voice-nativefier
```

### Manual Build from Source

1. Clone this repository:
   ```bash
   git clone https://github.com/bpawnzZ/google-voice-nativefier-mod.git
   cd google-voice-nativefier-mod
   ```

2. Build the package:
   ```bash
   makepkg -si
   ```

## 🛠️ Building from Source

### Prerequisites

- `base-devel` package group
- `npm` and `nodejs`
- `nativefier` (installed automatically as a dependency)

### Build Steps

```bash
# Clone the repository
git clone https://github.com/bpawnzZ/google-voice-nativefier-mod.git
cd google-voice-nativefier-mod

# Build the package
makepkg -s

# Install the built package
sudo pacman -U google-voice-nativefier-*.pkg.tar.zst
```

## 🚀 Usage

After installation, you can launch Google Voice Desktop in several ways:

- **Application Menu**: Look for "Google Voice Desktop" in your application menu
- **Terminal**: Run `google-voice-desktop`
- **Desktop Shortcut**: Click the desktop entry if created

## ⚙️ Configuration

The application is configured with the following Nativefier options:

- **Name**: `google-voice-desktop`
- **Icon**: Custom icon included in the package
- **User Agent**: Firefox 140.0 for optimal compatibility
- **Internal URLs**: All `*.google.com` domains
- **GPU**: Disabled for stability
- **WebRTC**: Enabled with H.264 codec support
- **Notification Counter**: Enabled with custom JavaScript injection

## 📁 Package Structure

```
/opt/google-voice-nativefier/          # Application files
/usr/bin/google-voice-desktop          # Binary symlink
/usr/share/applications/google-voice-desktop.desktop  # Desktop entry
/usr/share/pixmaps/google-voice-desktop.png  # Application icon
```

## 🔧 Customization

You can modify the build options by editing the `PKGBUILD` file:

- Change the user agent in the `build()` function
- Modify Electron arguments for different WebRTC configurations
- Update the icon or desktop entry files

## 🐛 Troubleshooting

### Application won't start
- Ensure all dependencies are installed: `sudo pacman -S npm nodejs-nativefier nodejs`
- Check if Nativefier is working: `nativefier --version`

### No notification counter
- The counter requires the custom JavaScript injection to work properly
- Check if the application has notification permissions

### Video calls not working
- Ensure WebRTC is enabled in your system
- Check firewall settings for WebRTC connections

## 📄 License

This package is licensed under the MIT License. See the `PKGBUILD` file for details.

Google Voice is a trademark of Google LLC. This package is not affiliated with or endorsed by Google.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/bpawnzZ/google-voice-nativefier-mod/issues)
- **AUR Page**: [AUR Package](https://aur.archlinux.org/packages/google-voice-nativefier)

## 🙏 Acknowledgments

- [Nativefier](https://github.com/nativefier/nativefier) for the amazing web-to-desktop wrapper
- Arch Linux community for the packaging infrastructure
- Google for providing Google Voice service

---

**Note**: This package is a community-maintained project and is not officially associated with Google or Google Voice.