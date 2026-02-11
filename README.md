# 🌤️ App de Clima - Portafolio M5

Proyecto desarrollado para el Módulo 5 del Bootcamp Frontend, enfocado en el manejo de JavaScript asíncrono, POO (Programación Orientada a Objetos) y consumo de APIs REST.

---

## 📝 Descripción

Esta aplicación permite visualizar el clima actual de múltiples ciudades y consultar un pronóstico detallado de 7 días para una ciudad específica. La App utiliza clases para gestionar la lógica de datos y la renderización dinámica de componentes visuales (cards, tablas y mensajes de resumen).

**Temática:** Dashboard meteorológico con análisis estadístico semanal.

---

## 🏗️ Estructura de Clases

El corazón de la aplicación es la clase **`WeatherApp`**, que centraliza las siguientes responsabilidades:

- **Gestión de Estado:** Maneja arreglos internos (`weather` y `cityForecast`) para almacenar la respuesta de la API.
- **Consumo de API:** Implementa métodos asíncronos (`fetchWeather` y `fetchWeatherByName`) utilizando `async/await` y `Promise.all` para peticiones concurrentes.
- **Renderización Dinámica:** \* `insertCardToDom`: Genera tarjetas dinámicas para el índice.
  - `mostrarLugar`: Renderiza el detalle principal de una ciudad.
  - `renderWeather` / `renderForecast`: Gestionan el flujo completo, incluyendo estados de carga (spinners).
- **Lógica de Negocio:** Incluye los métodos `estadisticasPronostico` y `definirEstadoPredominante` para el procesamiento de datos.

---

## 🌐 API Utilizada

El proyecto utiliza **WeatherAPI**, una interfaz robusta para datos meteorológicos.

- **Nombre:** [WeatherAPI](https://www.weatherapi.com/)

---

## 🔗 Repositorio del Proyecto

Puedes ver el código fuente y el historial de cambios aquí:

👉 [https://github.com/ZagatZ/Portafolio-M5-App-Clima](https://github.com/ZagatZ/Portafolio-M5-App-Clima)

---

_Desarrollado para el Portafolio del Módulo 5._
