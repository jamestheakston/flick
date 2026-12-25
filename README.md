# Flick

Send files between a Windows PC and a phone over your local network. No cable, cloud or account.

> **Status:** in development. The features below are planned.

## Features

- Pair your phone by scanning a QR code
- Approve each new phone on the PC
- Phone to PC: resumable uploads of large files
- PC to phone: drag files in, then download them on the phone
- Live progress on both devices

## Built with

- C# and WinUI 3 (Windows App SDK)
- ASP.NET Core (Kestrel) and SignalR
- QRCoder
- React, TypeScript and Vite for the phone page

## Getting started

You’ll need Windows 10 (1809 or later) or Windows 11, the latest .NET LTS SDK, Visual Studio with the WinUI workload, and Node.js.

1. Clone the repository.
2. Build the phone page with `npm install` and `npm run build` in its folder.
3. Open the solution in Visual Studio and run it.
4. Allow Flick through Windows Firewall on private networks.
5. With your phone on the same Wi-Fi, scan the QR code.

## Security

The local connection uses plain HTTP, so it isn’t encrypted. Use Flick only on networks you trust.

## License

MIT. See [LICENSE](LICENSE).
