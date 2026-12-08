# FutureSense

FutureSense is an ESP32 environmental monitor with a Python forecasting service and a browser dashboard. The node publishes air quality, temperature, humidity and motion readings over MQTT. The service stores each reading in SQLite and uses a bundled LSTM to forecast the first three measurements. The dashboard shows live readings, forecasts and the past hour of sensor history.

## Architecture

```mermaid
flowchart LR
    Node[ESP32 sensor node] -->|MQTT sensors/data| Broker[MQTT broker]
    Broker -->|Subscribed readings| Service[Python service]
    Service -->|Insert or replace| DB[(SQLite)]
    DB -->|Historical rows| Service
    Model[Keras model and scaler bundle] -->|Load at startup| Service
    Browser[Static dashboard] -->|WebSocket history request| Service
    Service -->|History, live readings and forecasts| Browser
```

[Server.py](AI/Server/Server.py) runs the Paho MQTT client on a background thread and the WebSocket server on an asyncio event loop. An incoming MQTT message appends a sample to an in-memory buffer, commits the raw reading to SQLite and schedules a live broadcast. A dashboard can connect after collection has started and request earlier readings. Only raw readings persist across restarts.

### Sensor readings

The [Arduino sketch](ESP32/Main_v3_ino/Main_v3_ino.ino) connects to Wi-Fi, requests NTP time with a fixed UTC+3 offset and waits 60 seconds for sensor stabilization. Once MQTT and local time are available, it samples on clock seconds divisible by five.

| Input | GPIO | Published value |
| --- | --- | --- |
| MQ-135 analog output | 35 | `aqi`, a project-specific 0–100 index derived from 30 averaged ADC samples and the configured clean/dirty resistance ratios. A nonpositive ADC average yields −1. |
| DHT11 data | 33 | `temp` in °C and `hum` in percent relative humidity. Both become −1 if either read fails. |
| PIR digital output | 34 | `presence`, 1 for a high signal and 0 for low. |
| Status LED | 2 | Driven low during MQTT reconnect attempts and high on connection. |

### Forecasting

[LSTM_Online.py](AI/Server/LSTM_Online.py) takes the latest 120 readings in arrival order. It clips AQI, temperature and humidity to the saved interquartile-range bounds and standardizes those three channels. Presence, sine/cosine pairs for hour and weekday, and a weekend flag complete the nine inputs per timestep. The saved model has two LSTM layers (64 and 32 units) and produces nine values, which the service converts back to sensor units.

The server first attempts prediction when the buffer holds **more than 120 readings**. The three horizon labels assume uninterrupted five-second sampling. Training builds each input window through row `i - 1` and selects targets at rows `i + 12`, `i + 60` and `i + 180`. Gaps in incoming samples therefore change the elapsed time represented by a window.

An incoming reading can trigger fine-tuning once the 2,880-reading buffer is full and more than 30 minutes have elapsed since startup or the previous trigger. The service copies the current model, fits the copy on buffered sequences in a worker thread for one epoch (batch size 32, no shuffling), then swaps it into memory. Restarting loads the bundled weights and begins with an empty buffer, even when SQLite already contains history.

## Getting started

### Prerequisites

- For sensor collection, use an ESP32 with the pin assignments above, an Arduino environment with ESP32 support, and the PubSubClient, ArduinoJson and DHT libraries.
- For the service, provide a Python environment with TensorFlow/Keras, NumPy, pandas, scikit-learn, joblib, websockets and paho-mqtt with callback API version 2. The model records Keras 3.13.0 and the scaler bundle records scikit-learn 1.7.2. The repository supplies the artifacts but no dependency manifest or tested version matrix.
- Provide a reachable MQTT broker. Docker is an option for running the supplied Mosquitto configuration. The static dashboard uses a browser and loads Chart.js, Font Awesome and fonts from external hosts.

### Connect the components

The addresses are hard-coded in source. Configure them for your hosts before starting the components.

| Connection | Where to configure it | How the defaults line up |
| --- | --- | --- |
| ESP32 → Wi-Fi and MQTT | `SSID`, `PASSWORD`, `MQTT_SERVER`, `MQTT_PORT` and `TOPIC` in the sketch | The publisher uses port `23253` and topic `sensors/data`. Use a broker address reachable from the board. |
| Python → MQTT | `MQTT_BROKER`, `MQTT_PORT` and `MQTT_TOPIC` in `Server.py` | Point the subscriber at the same broker and topic. The supplied Mosquitto listener uses container port `1883`. |
| Browser → Python | `new WebSocket(...)` in [app.js](AI/Web/app.js), and `WS_HOST` / `WS_PORT` in `Server.py` | Python listens on `0.0.0.0:8765`. The browser targets port `34564`. For a browser on the service host, set the client URL to `ws://localhost:8765`. |

1. **Start the broker.** To use the [Mosquitto Dockerfile](AI/Server/Dockerfile) from the repository root, publish the clients’ configured port to its listener. The [broker configuration](AI/Server/mosquitto.conf) allows anonymous clients, enables persistence under `/mosquitto/data/` and writes logs under `/mosquitto/log/`.

   ```sh
   docker build -t futuresense-mqtt AI/Server
   docker run -p 23253:1883 futuresense-mqtt
   ```

2. **Start the Python service** in another terminal with your Python environment active. Start from the repository root. The working directory matters because the model and scaler paths are relative to it. The service opens or creates `SensorNodeData.db` there and connects to MQTT before it starts the WebSocket listener.

   ```sh
   cd AI/Server
   python3 Server.py
   ```

3. **Upload the sketch** to the wired ESP32. Use the serial monitor at 115200 baud to follow Wi-Fi setup, time synchronization and sensor initialization.
4. **Open the [dashboard](AI/Web/index.html)** in a browser using the local HTML file. On connection it requests the previous hour, aligns historical readings to 720 five-second slots, and leaves missing slots empty. Each live message then replaces the oldest chart point and updates the sensor and forecast cards. History requests use the browser’s local clock, so use the node’s time zone to view the intended interval.

## Message interface and storage

The MQTT payload on `sensors/data` is a JSON object. For example, a node might publish the following reading.

```json
{"timestamp":"2025-12-18 22:05:10","aqi":56.7,"temp":21.8,"hum":61.7,"presence":0}
```

A missing timestamp defaults to the server’s local time and missing measurements default to −1. The `sensor_data` table uses the timestamp text as its sole primary key. Readings with identical timestamps replace the stored row. The payload and table have no node identifier, so two publishers reporting in the same second can overwrite each other’s history.

| WebSocket input | Output |
| --- | --- |
| New MQTT reading (server push) | `type: "live"` with `raw` ordered as `[timestamp, aqi, temp, hum, presence]`. The `prediction` field is null during warm-up or on prediction failure. Otherwise each of `aqi`, `temp` and `hum` contains `1m`, `5m` and `15m` values. |
| `{"type":"get_historical_time_interval","start":"2025-12-18 22:00:00","end":"2025-12-18 23:00:00"}` | `type: "historical"` with `raw` containing named-field objects like the MQTT example, ordered by timestamp with both endpoints included. |
| `{"type":"get_web_server_status"}` | `{"type":"web_server_status","status":"Running"}` |
| `{"type":"get_smart_node_status"}` | `type: "smart_node_status"` with an inverted freshness check. It returns `Online` when the last-message timer is **older** than 30 seconds and `Offline` otherwise. The dashboard marks the node active upon a live message. |

## Training and evaluation

The [offline LSTM notebook](AI/Model%20Trainers/LSTM_Offline.ipynb) reads [OfflineTrainingData.csv](AI/Data/OfflineTrainingData.csv), which contains 120,907 records with columns `Timestamp,AQI,Temp,Hum,Pres`. To reproduce the notebook workflow, use `AI/Model Trainers` as the working directory and provide Jupyter, Matplotlib and seaborn alongside the modeling dependencies. Running its save cells writes to the same [model and scaler directory](AI/Models%26Scalers/LSTM/) used by the service.

The notebook calculates clipping bounds across the input dataset, constructs overlapping windows, splits the resulting sequences in order (80% training, 20% validation), and fits the scalers on the training split. It tracks validation loss and MAE and plots actual versus predicted AQI for the first horizon. These are notebook evaluations. The repository contains no automated test suite.

The [other trainer notebooks](AI/Model%20Trainers/) include online LSTM experiments and linear regression, random forest and XGBoost comparisons. The three comparison notebooks reference `OldSensorNodeData.csv`, which is absent from the repository. [AI/main.py](AI/main.py) demonstrates asynchronous model swapping with a mock weight. Use `AI/Server/Server.py` for sensor collection and forecasting.
