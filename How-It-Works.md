## How It Works

1. The mobile app continuously monitors the rider’s GPS location.  
2. In the event of a crash, the app triggers an emergency routine.  
3. It searches for the nearest hospital using the Google Places API.  
4. The app sends the hospital contact number to the paired MCU (ESP32) over Bluetooth.  
5. Emergency services or contacts can then be notified immediately.