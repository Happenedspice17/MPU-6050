<div align="center">

<img src="docs/assets/banner.svg" alt="MPU-6050" width="100%">

### Código calibrado para leer el MPU-6050 con Arduino (enero 2023)

![Estado](https://img.shields.io/badge/estado-archivado_ene_2023-6e7781?style=for-the-badge)
![Arduino](https://img.shields.io/badge/Arduino-C%2B%2B-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![I2C](https://img.shields.io/badge/bus-I2C-0ea5e9?style=for-the-badge)
![Licencia](https://img.shields.io/badge/licencia-MIT-yellow?style=for-the-badge)

</div>

---

## 📑 Índice
- [Qué es](#-qué-es)
- [Conexión](#-conexión)
- [Cómo usarlo](#-cómo-usarlo)
- [Estructura](#-estructura)
- [Para Claude y otras IAs](#-para-claude-y-otras-ias)
- [Licencia](#-licencia)

## 🎯 Qué es
Sketches para leer el giroscopio/acelerómetro MPU-6050 desde Arduino, basados en el "MPU6050 Basic Example Code": una versión normal (funcional) y otra con cuaterniones que elimina el bias del sensor. A la versión calibrada le faltan algunos condicionales.

## 🔌 Conexión
```mermaid
flowchart LR
  subgraph MPU[MPU-6050]
    V[3.3V] --- G[GND] --- SDA --- SCL
  end
  subgraph ARD[Arduino]
    V2[3.3V] --- G2[GND] --- A4 --- A5
  end
  V -.-> V2
  G -.-> G2
  SDA -.-> A4
  SCL -.-> A5
```
| MPU-6050 | Arduino |
|---|---|
| 3.3V | 3.3V |
| SDA | A4 |
| SCL | A5 |
| GND | GND |

> El sensor no tolera 5 V; el ejemplo original usa una placa de 3.3 V e I2C rápido (400 kHz).

## 🚀 Cómo usarlo
1. Copia `Libraries/MPU6050.h` y `Libraries/MPU6050.cpp` junto al sketch (o a tu carpeta de librerías).
2. Abre `Example/Gyro_without_ifs.ino` (básico) o `Example/Gyro_quaternations_without_ifs.ino` (cuaterniones).
3. Compila, sube y abre el monitor serie.

## 🗂️ Estructura
| Ruta | Qué es |
|---|---|
| `Example/` | Los dos sketches `.ino` |
| `Libraries/` | Librería `MPU6050.h` / `.cpp` |
| `tools/mapa.py` | Genera `MAPA.md` |

## 🤖 Para Claude y otras IAs
Lee `MAPA.md` y `CLAUDE.md` antes de explorar.

## 📄 Licencia
[MIT](LICENSE) © 2023 Happenedspice17 (Carlos Emiliano Escamilla Garibay).
