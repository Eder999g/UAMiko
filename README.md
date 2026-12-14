# UAMiko v1.0.0 — Orquestador de Configuración de Red Multifabricante

Aplicación de escritorio para Windows diseñada para el aprovisionamiento concurrente, respaldo y restauración de enrutadores **Cisco IOS** y **Juniper JunOS** mediante SSH. Desarrollada como proyecto tecnológico en la Licenciatura en Ingeniería en Computación (**UAM-Azcapotzalco**).

## Características principales

* **Aprovisionamiento concurrente:** Configuración simultánea de múltiples enrutadores mediante arquitectura multihilo sin congelar la interfaz gráfica.
* **Motor matemático VLSM:** Segmentación automática de subredes LAN y enlaces punto a punto (`/30`) con prevención dinámica de colisiones IP.
* **Modo Golden (Despliegue masivo):** Carga de inventarios desde archivos Excel (`.xlsx`) combinados con perfiles maestros por fabricante.
* **Enrutamiento y redistribución:** Generación dinámica de configuraciones para direccionamiento IPv4, `Loopback0`, ruteo estático, OSPF (Área 0), EIGRP (Cisco IOS) y redistribución mutua.
* **Respaldo y restauración selectiva:** Extracción de configuraciones limpias excluyendo la interfaz de gestión SSH y restauración individual con protección de conectividad.

## Descarga y ejecución (Windows x64)

1. Dirígete a la sección [**Releases**](../../releases) en el panel derecho de este repositorio y descarga el paquete comprimido **`UAMiko_v1.0.0.zip`**.
2. Extrae todo el contenido del `.zip` en una carpeta local con permisos de escritura (por ejemplo, `C:\UAMiko\`).
3. Ejecuta **`UAMiko.exe`**.

> **Notas de operación:**
> * Para ejecutar **UAMiko v1.0.0** se recomienda un procesador de 2.0 GHz o superior y al menos 4 GB de RAM en Windows 10/11 (64 bits).
> * Al tratarse de un ejecutable empaquetado sin firma digital comercial, Windows Defender puede mostrar una advertencia preventiva al abrirlo por primera vez; basta con autorizar su ejecución en *Más información $\rightarrow$ Ejecutar de todas formas*.

## Disponibilidad del código fuente

De acuerdo con los lineamientos de entrega del proyecto tecnológico, el paquete íntegro con el código fuente de **UAMiko v1.0.0** fue entregado formalmente a la **División de Ciencias Básicas e Ingeniería (DCBI)** y a la **Coordinación de Estudios de la Licenciatura en Ingeniería en Computación** de la **Universidad Autónoma Metropolitana, Unidad Azcapotzalco**.
