# Raspberry Pi dashboard

The Flask + Flask-SocketIO application subscribes to MQTT events and publishes manual override commands. Install dependencies with `pip install -r requirements.txt`, start a local Mosquitto broker, and run `python app.py`.

Configuration environment variables:

- `MQTT_HOST` (default `localhost`)
- `MQTT_PORT` (default `1883`)
- `FLASK_SECRET_KEY` (set a strong random value for deployment)

The dashboard source is included. A trained ML model or ML inference module was not present in the supplied GitHub export.
