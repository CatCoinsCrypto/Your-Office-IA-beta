# Your office IA · Cartera en Vivo

**Your office IA** es una aplicación web interactiva de simulación y seguimiento de mercados financieros en tiempo real que coordina un equipo de **10 bots especialistas organizados en 5 parejas operativas**, ejecutándose íntegramente en el navegador sin necesidad de backend ni instalaciones.

---

## Características Principales

* **Equipo de 10 especialistas en 5 parejas temáticas:** Cada pareja opera con un estilo y horizonte temporal propio sobre criptomonedas y acciones[span_0](start_span)[span_0](end_span):
  * **Pareja 1 · Cripto:** Ale (`BTC-EUR`) y Javi (`ETH-EUR`)[span_1](start_span)[span_1](end_span)
  * **Pareja 2 · Acciones de valor:** Poveda (`AAPL`) y Dani (`MSFT`)[span_2](start_span)[span_2](end_span)
  * **Pareja 3 · Day Trading intradía:** Lucano (`SOL-EUR`) y Velázquez (`NVDA`)[span_3](start_span)[span_3](end_span)
  * **Pareja 4 · Corto Plazo (Swing):** Armando (`XRP-EUR`) y Víctor (`TSLA`)[span_4](start_span)[span_4](end_span)
  * **Pareja 5 · Largo Plazo / Posición:** Mencey (`ADA-EUR`) y Sergio (`SAN`)[span_5](start_span)[span_5](end_span)
* **Decisiones explicables en tiempo real:** Cada bot documenta en lenguaje claro el motivo de apertura de posición, el seguimiento si el precio retrocede tras la compra y la causa exacta del cierre (toma de beneficios o corte de protección)[span_6](start_span)[span_6](end_span).
* **Tres modos operativos dinámicos:** Permite alternar al instante entre **Conservador**, **Medio** y **Agresivo**, recalculando umbrales de entrada, porcentaje de capital asignado por operación, objetivos de ganancia y stops[span_7](start_span)[span_7](end_span).
* **Clasificación y estadísticas individuales:** Ranking en vivo de los 10 bots por rentabilidad neta (€ y %) junto con métricas diarias, porcentaje de acierto y capital inicial personalizable por especialista o en bloque[span_8](start_span)[span_8](end_span).
* **Datos en vivo y almacenamiento local portátil:** Conecta por WebSocket con Coinbase para criptomonedas en tiempo real, admite clave opcional de Finnhub para acciones y guarda el progreso en `localStorage` con exportación e importación de copias de seguridad en formato `.json`[span_9](start_span)[span_9](end_span).

---

## Cómo Usarlo

1. **Acceso directo:** Abre la web publicada en GitHub Pages o abre el archivo `index.html` directamente en cualquier navegador moderno (escritorio o móvil)[span_10](start_span)[span_10](end_span).
2. **Cotizaciones de acciones (opcional):** Introduce tu clave gratuita de [Finnhub](https://finnhub.io/) en la barra superior y pulsa **Guardar clave** para activar el seguimiento de acciones junto a las criptomonedas[span_11](start_span)[span_11](end_span).
3. **Personalización:** Ajusta el capital inicial global o individual de cada bot y selecciona el modo de inversión (**Conservador**, **Medio** o **Agresivo**)[span_12](start_span)[span_12](end_span).
4. **Copias de seguridad:** Usa **Descargar copia (.json)** para respaldar tu historial o transferirlo a otro dispositivo mediante **Restaurar copia (.json)**[span_13](start_span)[span_13](end_span).

---

## Arquitectura

* **Frontend autónomo:** Archivo único `index.html` con HTML5, CSS3 y JavaScript puro (*vanilla JS*), sin dependencias externas ni pasos de compilación[span_14](start_span)[span_14](end_span).
* **Privacidad por diseño:** Cada usuario mantiene su propia fecha de inicio, historial diario, bitácora y clave API localmente en su navegador[span_15](start_span)[span_15](end_span).

---

## Aviso Legal

Las cotizaciones, señales y simulaciones mostradas en **Your office IA** tienen fines exclusivamente informativos y educativos. No constituyen asesoramiento financiero ni ejecutan órdenes con dinero real.
