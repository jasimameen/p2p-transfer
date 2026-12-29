# P2P Transfer

A small Flutter experiment: two phones, no internet, talking over a Wi-Fi hotspot and a plain TCP socket.

## What it does today

- Opens a TCP server on port 3000 and prints what it receives.
- Connects as a client and sends a short test message.
- Reads the Wi-Fi details (IP, BSSID, signal strength) with `wifi_iot`.

It is a proof of concept. The client address is still fixed in the code, and it sends text, not files yet.

## Where to look

- [`lib/core/server.dart`](lib/core/server.dart): the socket server and client
- [`lib/presentation/home/home_screen.dart`](lib/presentation/home/home_screen.dart): the screen with the buttons

## Run it

```bash
git clone https://github.com/jasimameen/p2p-transfer.git
cd p2p-transfer
flutter pub get
flutter run
```

## What comes next

The next version is a drop point for big files, for home servers and small film or photo crews.

- People scan a code and send files from their browser, with no app and no account
- A dropped connection carries on where it stopped
- Each file is checked when it arrives
- Files land in one normal folder you choose

![Design of the drop point, with sample data](docs/design/drop-point.png)

*A design with sample data. It is not built yet.*

Need this today? [copyparty](https://github.com/9001/copyparty) and [LocalSend](https://github.com/localsend/localsend) are both free and very good.
