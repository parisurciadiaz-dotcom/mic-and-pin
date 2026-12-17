# 🎙️ Mic and Pin — Dispositivo Portátil de Captura de Audio

![CONCORA](https://img.shields.io/badge/Startup-CONCORA-111827?style=for-the-badge)
![Hardware](https://img.shields.io/badge/MCU-ESP32--C3-0284C7?style=for-the-badge&logo=espressif&logoColor=white)
![Audio Codec](https://img.shields.io/badge/Codec-ES8311-0D9488?style=for-the-badge)
![Connectivity](https://img.shields.io/badge/Wi--Fi%20%2B%20USB--C-4F46E5?style=for-the-badge)
![Battery](https://img.shields.io/badge/Autonom%C3%ADa-%E2%89%8812h%20%7C%202000mAh-16A34A?style=for-the-badge)
![Weight](https://img.shields.io/badge/Peso-%E2%89%8878g-D97706?style=for-the-badge)
![Flash](https://img.shields.io/badge/Buffer-8MB%20Flash-9333EA?style=for-the-badge)

Prototipo de hardware portátil tipo *badge* (sujeción con clip magnético, botón único y LED de estado) diseñado para capturar audio de forma continua y transmitirlo en tiempo real vía Wi-Fi a un servidor, evitando el peso, consumo y distracciones de usar teléfonos o mini-PCs durante jornadas de 8 a 12 horas.

- **Autor:** Cristian Eduardo Urcia Diaz
- **Web / Contacto:** [https://concora.mx/](https://concora.mx/) | `@concora_mx`
- **Fecha del documento:** 18 de julio de 2026

> 💡 **Propuesta clave:** Captura continua en solapa con transmisión en tiempo real por Wi-Fi y respaldo local automático en memoria flash cuando se cae la red.

---

## 🎯 1. Problema y Solución

### ❌ El problema
El uso de teléfonos o mini-PCs para registrar conversaciones comerciales presenta fricciones operativas:
- **Peso (> 200 g):** incomodidad en jornadas de 8 a 12 horas.
- **Consumo energético alto:** recargas frecuentes e interrupciones.
- **Uso de pantalla y apps:** necesidad de desbloquear y abrir aplicaciones, generando distracción y pérdida de atención al cliente.

### ✅ La solución
**Mic and Pin** es un *badge* ligero (~78 g) con clip magnético para solapa, un botón de encendido y un LED verde de estado, orientado a captura continua con transmisión Wi-Fi en tiempo real y respaldo local cuando se pierde la conexión.

---

## 📊 2. Especificaciones y Métricas Clave

| Parámetro | Valor |
| :--- | :--- |
| **Peso total** | ≈ 78 g |
| **Dimensiones** | 45 × 30 × 12 mm |
| **Autonomía** | ≈ 12 horas (batería Li-Po 2000 mAh) |
| **Coste unitario estimado** | ≈ USD 16 (sin LTE) |
| **Consumo activo** | ≈ 170 mA |
| **Consumo deep-sleep** | ≈ 5 mA |
| **Tiempo de carga** | ~1 hora (USB-C 5V/3A) |
| **Buffer offline** | 8 MB SPI-Flash (≈ 1 hora de audio) |

---

## 🧩 3. Arquitectura de Hardware y BOM

- **Procesamiento y conectividad:** ESP-32-C3 (MCU + Wi-Fi).
- **Captura y conversión de audio:** Micrófono y codec ES8311.
- **Gestión de energía:** Batería Li-Po de 2000 mAh (3.7 V) con carga/gestión (TP4056 + buck-boost 3.3 V / PMIC) y conector USB-C.
- **Almacenamiento temporal:** Memoria SPI-Flash de 8 MB para *buffer* de audio y soporte OTA.
- **Interfaz física:** Switch táctil/botón de encendido y LED indicador de estado.

*(Opcional: si subes tus imágenes o esquemáticos al repositorio, puedes enlazarlos aquí, por ejemplo: `![Mock-up](ruta/a/tu-imagen.png)`).*

---

## 💾 4. Respaldo en Memoria Ante Pérdida de Wi-Fi

Cuando la conexión Wi-Fi se interrumpe, el firmware escribe bloques de audio de **256 KB (≈ 2 s)** con marca de tiempo en la memoria **SPI-Flash de 8 MB** y los reenvía al servidor al recuperar la red, evitando la pérdida de fragmentos:

```c
#define FLASH_FILE "/audio_buffer.bin"
#define BLOCK_SIZE (256 * 1024) // 256 KB

void loop() {
  if (wifi_is_up()) {
    if (flash_pending()) {
      flush_flash_to_server();
    }
    read_i2s(buf);
    udp_send(buf);
  } else {
    read_i2s(buf);
    flash_append(FLASH_FILE, buf, BLOCK_SIZE);
  }
}
```

---

## ⚖️ 5. Decisiones de Diseño (Trade-offs) y Logística

- **ESP-32-C3 vs. Raspberry Pi 4:** menor consumo, menor coste y tamaño compacto frente a > 500 mA y > USD 30.
- **Batería 2000 mAh vs. 1500 mAh:** cumple la meta de ~12 h de autonomía (1500 mAh quedaría en ~9 h).
- **Flash 8 MB vs. 4 MB:** ofrece ~1 hora de respaldo frente a solo 30 minutos con 4 MB.
- **Carcasa PLA vs. ABS:** evita costes elevados de molde de inyección en etapa de prototipado.
- **Sin pantalla OLED (solo LED):** reduce consumo y peso innecesarios para captura de audio.

> 📦 **Logística y escalado:** Abastecimiento contemplado con MOQ de 100 unidades (componentes vía Alibaba, PCB + ensamblado vía PCBWay y carcasa local), con proyección de coste total cercano a **≈ USD 12/unidad** en lotes de 1000 unidades.

---

## 📄 6. Documentación del Proyecto

- **Especificación completa en PDF:** [`mic-and-pin.pdf`](mic-and-pin.pdf)
