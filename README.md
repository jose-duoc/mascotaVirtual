# 🐾 Waffle - Tu Mascota Virtual en Python

¡Bienvenido a **Waffle**, una mascota virtual interactiva basada en texto que vive directamente en tu terminal! Inspirado en los clásicos Tamagotchi, tu misión es mantener a Waffle alimentado, feliz y saludable. ¡Cuidado con dejar que su energía llegue a cero!

---

## 🚀 Características

*   **Mecánica de juego simple:** Toma decisiones basadas en un menú interactivo.
*   **Gestión de estados:** Elige sabiamente; alimentar, jugar o ignorar a Waffle afectará sus niveles de energía y felicidad de formas distintas.
*   **Gráficos ASCII:** Revisa el estado de salud de Waffle para ver un lindo diseño artístico en la terminal.

---

## 📊 Mecánicas de Juego

Cada acción que tomas tiene un impacto directo en el estado de Waffle:

| Acción | ⚡ Energía | ❤️ Felicidad | Descripción |
| :--- | :---: | :---: | :--- |
| **1. Alimentar** | `+20` | `+1` | Le da un delicioso bocadillo a Waffle. |
| **2. Jugar** | `-15` | `+20` | Waffle se cansa, ¡pero se divierte muchísimo! |
| **3. Ver Estado** | `0` | `0` | Muestra el arte ASCII y las estadísticas actuales. |
| **4. No hacer nada**| `-5` | `-10` | Waffle se aburre y pierde un poco de energía. |

> ⚠️ **¡Alerta!** Si la energía de Waffle llega a `0` o menos, el juego terminará.

---

## 🛠️ Requisitos e Instalación

Para jugar con Waffle, solo necesitas tener instalado **Python 3**.

1. Clona este repositorio en tu máquina local:
```bash
   git clone [https://github.com/TU_USUARIO/waffle-mascota-virtual.git](https://github.com/TU_USUARIO/waffle-mascota-virtual.git)
Navega al directorio del proyecto:

Bash
   cd waffle-mascota-virtual
Ejecuta el script:

Bash
   python mascotaVirtual.py
