# Knowledge Data

This directory contains sample knowledge documents in Markdown format.

The full dataset includes **735 IT technical support articles** covering 6 categories:
- Operating System (Windows/Linux installation, configuration, troubleshooting)
- Hardware (screen, keyboard, battery, power issues)
- Network (WiFi, Bluetooth, VPN connectivity)
- Software (drivers, application compatibility)
- Security (antivirus, system protection)
- Peripheral Devices (printers, external displays)

To build the complete knowledge base, run the crawler:

```bash
cd backend/knowledge
python -m cli.crawl_cli
```
