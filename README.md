# 🌤️ App de Clima - Portafolio M5

Una aplicación web moderna y funcional diseñada para consultar información meteorológica en tiempo real, desarrollada como parte del Bootcamp Frontend.

---

## 📝 Descripción del Proyecto

Esta **App de Clima** permite a los usuarios buscar el estado del tiempo actual en cualquier ciudad del mundo. El objetivo principal es ofrecer una interfaz intuitiva donde se visualicen datos clave como temperatura, humedad y condiciones climáticas, aplicando conceptos avanzados de manipulación del DOM y consumo de APIs externas.

**Temática:** Minimalismo y eficiencia de datos.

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
