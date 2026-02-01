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
- **Audio Optimizations**: Enhanced microphone quality and call performance with system-level echo cancellation
- **Low Latency Audio**: PipeWire configuration for real-time call quality
- **GPU Acceleration**: Enabled for optimal WebRTC performance

## 📦 Installation

### From AUR (Arch User Repository)

```bash
# Using yay (recommended)
yay -S google-voice-nativefier-mod

# Using paru
paru -S google-voice-nativefier-mod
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
- **GPU**: Enabled for optimal WebRTC performance
- **WebRTC**: Enabled with H.264 codec support and PipeWire capturer
- **Audio Optimizations**: System-level echo cancellation, high-priority audio processing, 48kHz sample rate
- **Notification Counter**: Enabled with custom JavaScript injection

## 🎤 Audio Optimization & Call Quality

This package includes comprehensive audio optimizations for superior call quality:

### **Electron Audio Flags**
The application uses the following Electron command-line arguments for optimal audio:

```bash
--electron-args "--enable-features=WebRTCPipeWireCapturer,WebRTC-H264WithOpenH264FFmpeg \
--audio-process-high-priority \
--system-aec-enabled \
--alsa-enable-upsampling \
--audio-output-sample-rate=48000 \
--alsa-output-buffer-size=1024"
```

**What each flag does:**
- `--audio-process-high-priority`: Gives audio processing higher CPU priority
- `--system-aec-enabled`: Enables system-level echo cancellation
- `--alsa-enable-upsampling`: Upsamples audio below 32kHz to 48kHz
- `--audio-output-sample-rate=48000`: Sets fixed CD-quality 48kHz sample rate
- `--alsa-output-buffer-size=1024`: Optimizes ALSA buffer for low latency

### **PipeWire Low-Latency Configuration**
For optimal real-time audio performance, configure PipeWire:

```bash
sudo tee /etc/pipewire/pipewire.conf.d/99-lowlatency.conf << 'EOF'
context.properties = {
    default.clock.rate = 48000
    default.clock.quantum = 1024
    default.clock.min-quantum = 32
    default.clock.max-quantum = 2048
}
EOF
```

### **ALSA Configuration**
Create `~/.asoundrc` for direct hardware access:

```bash
tee ~/.asoundrc << 'EOF'
pcm.!default {
    type plug
    slave.pcm "hw:0,0"
}

ctl.!default {
    type hw
    card 0
}
EOF
```

### **Expected Improvements**
- **Clearer microphone audio** with echo cancellation
- **Lower latency** in voice and video calls
- **Better audio quality** with 48kHz upsampling
- **More stable audio** during CPU-intensive tasks
- **Improved GPU performance** for WebRTC video encoding

### **Testing Audio Quality**
```bash
# Test microphone
arecord --format=S16_LE --duration=5 --file-type=raw test.raw
aplay --format=S16_LE test.raw

# Check WebRTC statistics in Google Voice
# Press Ctrl+Shift+I → WebRTC Internals tab
```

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
- Adjust audio optimization flags for your specific hardware
- Update the icon or desktop entry files

### **Audio Optimization Tuning**
You can fine-tune the audio settings in the `PKGBUILD`:

- **Buffer Size**: Adjust `--alsa-output-buffer-size` (1024 is recommended)
- **Sample Rate**: Change `--audio-output-sample-rate` (48000 for CD quality)
- **Echo Cancellation**: Remove `--system-aec-enabled` if causing issues
- **Upsampling**: Remove `--alsa-enable-upsampling` if experiencing audio artifacts

### **GPU Configuration**
- For systems with GPU issues, you can add `--disable-gpu` back
- For better performance, consider adding `--ignore-gpu-blocklist`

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
- Verify GPU acceleration is working: remove `--disable-gpu` if present in PKGBUILD

### Poor audio quality or echo
- Ensure PipeWire is installed: `sudo pacman -S pipewire pipewire-pulse pipewire-alsa wireplumber`
- Restart PipeWire: `systemctl --user restart pipewire pipewire-pulse`
- Check echo cancellation is enabled: `--system-aec-enabled` should be in Electron args
- Verify audio sample rate: `pactl list sources | grep sample`

### High latency in calls
- Check PipeWire configuration: `cat /etc/pipewire/pipewire.conf.d/99-lowlatency.conf`
- Adjust buffer size in PKGBUILD: `--alsa-output-buffer-size` (lower = less latency, higher = more stability)
- Ensure audio process priority: `--audio-process-high-priority` should be enabled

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
- Chromium/Electron developers for comprehensive audio and WebRTC optimization flags
- PipeWire and ALSA communities for low-latency audio infrastructure

---

**Note**: This package is a community-maintained project and is not officially associated with Google or Google Voice.
