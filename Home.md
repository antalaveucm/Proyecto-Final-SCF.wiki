# ESP32 Monitoring System Wiki

## Introducción
Este proyecto implementa un sistema ciber-físico para la comunicación y monitoreo de datos recolectados por sensores conectados a una placa ESP32. El sistema integra protocolos de comunicación MQTT, almacenamiento en InfluxDB, y visualización mediante Grafana.

## Requisitos

### Hardware
- Placa ESP32.
- Sensores compatibles (por ejemplo: sensores de temperatura, humedad, etc.).
- Ordenador o servidor local para correr los servicios.

### Software
- Docker y Docker Compose.
- Telegraf.
- Mosquitto (servidor MQTT).
- InfluxDB.
- Grafana.

### Archivos necesarios
- Archivos de configuración:
  - `docker-compose.yml`
  - `telegraf.conf`
  - `mosquitto.conf`
  - `influxdb.conf`
  - Configuración de dashboards y datasources para Grafana (`dashboards.yml`, `datasources.yml`, `default.json`).
- Sketch Arduino para ESP32: `sketch_jan18a.ino`.

## Arquitectura del Sistema
El sistema consta de los siguientes componentes:
1. **ESP32**: Recoge datos de los sensores y los envía a un servidor MQTT.
2. **Mosquitto (MQTT)**: Protocolo de comunicación para transmitir datos entre el ESP32 y Telegraf.
3. **Telegraf**: Recibe datos de MQTT y los inserta en InfluxDB.
4. **InfluxDB**: Almacena los datos de los sensores para su análisis.
5. **Grafana**: Visualiza los datos en paneles interactivos.

## Configuración del Sistema

### 1. Docker Compose
El archivo `docker-compose.yml` define los servicios necesarios:
- Mosquitto
- Telegraf
- InfluxDB
- Grafana

Ejemplo de uso:
```bash
docker-compose up -d
```

### 2. Mosquitto
Configura la seguridad del servidor MQTT en `mosquitto.conf`:
```plaintext
allow_anonymous false
listener 1885
persistence true
persistence_location /mosquitto/data/
password_file /mosquitto/config/passwd
log_dest file /mosquitto/log/mosquitto.log
```

### 3. Telegraf
El archivo `telegraf.conf` configura la entrada MQTT y la salida a InfluxDB:
```plaintext
[[inputs.mqtt_consumer]]
  servers = ["tcp://mosquitto:1885"]
  topics = ["sensors/#"]
  data_format = "json"

[[outputs.influxdb]]
  urls = ["http://influxdb:8086"]  # Dirección de InfluxDB
  database = "piscina"            # Base de datos que usará InfluxDB
  # username = "admin"              # Usuario de InfluxDB
  # password = "admin123"            # Contraseña de InfluxDB
  skip_database_creation = true
```

### 4. InfluxDB
El archivo `influxdb.conf` define la configuración para almacenamiento de datos. Configura tu base de datos en InfluxDB para almacenar los datos de Telegraf.

### 5. Grafana
- Define las fuentes de datos en `datasources.yml`:
```yaml
apiVersion: 1
datasources:
  - name: mqtt_consumer
    type: influxdb
    access: proxy
    url: http://influxdb:8086
    isDefault: true
    database: piscina
```
- Carga dashboards utilizando `dashboards.yml` y `default.json`.

### 6. ESP32
Carga el sketch `sketch_jan18a.ino` en tu ESP32. Configura la red Wi-Fi y los tópicos MQTT para enviar los datos.

## Despliegue y Ejecución
1. Clona este repositorio en tu máquina local:
   ```bash
   git clone <URL del repositorio>
   ```
2. Ejecuta el stack de Docker:
   ```bash
   docker-compose up -d
   ```
3. Configura el ESP32 y verifica que los datos lleguen al servidor MQTT.
4. Accede a Grafana en `http://localhost:3000` y verifica los paneles.

## Uso de Sensores ESP32
El sketch de Arduino está configurado para enviar los datos en formato JSON al servidor MQTT:
```json
{
  "temperature": 25.3,
  "humidity": 60
}
```
Modifica el código para añadir nuevos sensores o cambiar el formato de los datos.

## Visualización de Datos
Los dashboards de Grafana proporcionan una vista interactiva de los datos recolectados. Los archivos de configuración de Grafana ya incluyen un dashboard para monitorear las métricas.

## Solución de Problemas
- **No llegan datos a InfluxDB:** Verifica la conexión entre Telegraf y MQTT.
- **Error en Grafana:** Revisa las configuraciones de datasources y dashboards.
- **El ESP32 no envía datos:** Asegúrate de que está conectado al Wi-Fi y que los tópicos MQTT son correctos.

## Contribuir al Proyecto
1. Realiza un fork de este repositorio.
2. Crea una rama para tus cambios:
   ```bash
   git checkout -b feature/nueva-funcionalidad
   ```
3. Haz tus cambios y crea un pull request.

---

Para más información, contacta al equipo del proyecto.


