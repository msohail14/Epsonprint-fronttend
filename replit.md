# Grand Prix - Printer Test

## Overview
A minimal single-page web app for testing Epson printer integration via an Android bridge (`window.EpsonBridge`). Built with plain HTML/CSS/JS, no frameworks.

## Project Structure
- `public/index.html` — Single-page UI with printer test buttons
- `server.js` — Simple Node.js HTTP server serving static files on port 5000

## Features
- Printer IP input (default: 192.168.100.61)
- "Print Test Receipt" button — calls `window.EpsonBridge.printDemo(ip)`
- "Print Kitchen Ticket" button — calls `window.EpsonBridge.printKitchenTicket(ip, orderNo, dateTime, tableNo, itemsJson)` with sample data
- Status message area with color-coded feedback
- Mobile-friendly responsive design

## Deployment
- Static deployment using the `public/` directory
- No build step required
