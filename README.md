# Sistema de Votación Electrónica con MQTT

## Descripción
Proyecto de votación electrónica distribuida. Los votantes pueden participar usando sus dispositivos móviles escaneando un código QR, y los resultados se muestran en tiempo real en un dashboard.

## Componentes
- **Admin Panel:** Crea votaciones, genera QR codes y controla inicio/fin.
- **Web App:** Recibe votos de los dispositivos y publica resultados.
- **Dashboard:** Visualiza los resultados en tiempo real con gráficas.
- **MQTT Broker:** Centraliza mensajes entre los componentes.

## Instalación
```bash
python3 -m venv venv
source venv/bin/activate
pip install paho-mqtt flask "qrcode[pil]" pillow matplotlib pandas
