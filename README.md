# Photobooth

A browser-based photobooth app for event hire. It runs in Chrome or Edge on a laptop or Surface, works offline once loaded, and is built so the booth can only be used during the client's booked hours.

**Live version:** https://punit-code.github.io/photobooth/

## Features

- **Booking timer lock**
  - Set a booking window (for example 6 PM to 11 PM), or a countdown that starts when the operator presses Start.
  - Outside the booked time, guests see a full-screen "Photobooth time has expired" message that you can edit.
  - Guests get a warning before closing time.
  - Operators can extend the time by 15, 30 or 60 minutes, or close the booth straight away.
- **Camera:** works with any webcam, or a DSLR set up as a webcam (Canon EOS Webcam Utility, Nikon Webcam Utility, Sony Imaging Edge Webcam, or an HDMI capture card). A built-in demo camera is available for testing.
- **Layouts:** 2×6 photo strips (2 to 4 photos, printed two per 4×6 sheet) and 4×6 postcards (1 to 4 photos).
- **Custom design:** event title, date line, colours, lettering style, a background image and PNG frame overlays. Template downloads give the exact photo positions.
- **Boomerang and video:** both are recorded inside the same artwork as the print and saved as MP4 where the browser supports it.
- **Filters:** Natural, Glam, Glam B&W, Black & white, Vintage, Warm, Cool, Vivid.
- **Printing:** unlimited or limited prints per event, a cap on copies per photo, and a print counter.
- **Sharing:** AirDrop and the system share menu (Safari on iPad, iPhone and Mac), Download, plus Email and Text requests. Requests are saved for later, or posted to a webhook if one is set.
- **Gallery and stats:** every capture is stored in the browser so it can be downloaded after the event.

## Running it

### Option 1: GitHub Pages (easiest)
1. Open https://punit-code.github.io/photobooth/ in Chrome or Edge.
2. Allow camera access when asked.

### Option 2: Offline on the booth computer
1. Download `index.html` from this repo.
2. Double-click it to open it in Chrome.

### Operator settings
- Press **F2**, or tap the top-left corner of the screen 5 times quickly.
- The default PIN is **1234**. Change it under *Booking timer → Operator access* before using the booth at an event.

### Kiosk printing (Windows)
1. Set the photo printer (for example a DNP) as the default printer, with 4×6 paper.
2. Start Chrome in kiosk mode so prints skip the print dialog:

```
chrome.exe --kiosk --kiosk-printing "https://punit-code.github.io/photobooth/"
```

## Known limits

- A browser can only use a DSLR as a webcam, so photos are video resolution (about 1080p), not full-resolution stills.
- AirDrop only appears when the booth runs in Safari on Apple devices.
- Email and SMS sending need an external service (for example a Zapier or Make.com webhook, or Twilio). Until one is connected, requests are saved and can be exported as CSV.
- Settings and captures are stored in the browser on that one computer.

## Roadmap

- Electron desktop app with direct USB DSLR control (Canon EDSDK / gPhoto2) for full-resolution photos.
- Built-in email and SMS sending.
- Saved event presets for back-to-back bookings.
- Cloud gallery with QR code downloads.
