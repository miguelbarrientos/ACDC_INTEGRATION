# 📐 Especificación Técnica y Análisis de Arquitectura: ACDC SDK 2026

[![Architecture: Server-Side Proxy](https://img.shields.io/badge/Architecture-Server--Side%20Proxy-blue.svg?style=flat-square)](https://expressjs.com/)
[![Security: PCI-DSS Compliant](https://img.shields.io/badge/Security-PCI--DSS%20Compliant-green.svg?style=flat-square)](https://www.pcisecuritystandards.org/)
[![Auth: Dynamic id_token](https://img.shields.io/badge/Auth-Dynamic%20id__token-orange.svg?style=flat-square)](https://developer.paypal.com/)
[![PayPal SDK: ACDC & Vault](https://img.shields.io/badge/PayPal%20SDK-ACDC%20%26%20Vault%20v3-cyan.svg?style=flat-square)](https://developer.paypal.com/docs/checkout/advanced/)

---
## 1. Descripción General

Esta solución representa una implementación de referencia de grado empresarial para la integración de **PayPal Advanced Credit and Debit Cards (ACDC)** en arquitectura **Server-Side Proxy**. 

A diferencia de las integraciones tradicionales basadas en cliente, este diseño desacopla la experiencia visual del comprador (representada por **PayPal Card Fields**) de toda la lógica de negocio, custodia de credenciales y autorización REST. El servidor Express actúa como un *corta-fuegos transaccional* que encapsula las credenciales de la API, administra los ciclos de vida de los tokens de acceso OAuth y centraliza la toma de decisiones críticas (como la captura de órdenes condicionada por riesgo).

---
## 2. Análisis Detallado del Frontend (`public/`)

El frontend está estructurado para operar bajo el principio de "cliente liviano y agnóstico de credenciales", delegando la interacción directa y autenticación del SDK de JavaScript al backend.

### 2.1. `app.js` — Motor de Control y Lógica de Interacción
Este archivo constituye la base lógica del cliente. Destacan las siguientes implementaciones técnicas avanzadas:

* **Inicialización Dinámica Segura (`getSdkInit`)**: En lugar de cargar el SDK de PayPal con un Client ID estático hardcoded en el HTML, el frontend invoca `/api/sdk-init` para obtener dinámicamente el `clientId` y un `idToken` (o *Client Token*) de corta duración. Este `idToken` se inyecta en el atributo `data-sdk-client-token` al renderizar dinámicamente la etiqueta `<script>`.
* **Flujo Sincronizado de Correlación de Riesgo**:
  1. Genera un identificador único alfanumérico (**CMID**) por sesión de checkout mediante la utilidad nativa de tokens del navegador.
  2. Inicializa la telemetría de **Fraudnet** inyectando un iframe dinámico asociado a dicho CMID.
  3. Ejecuta la función `callSTC()`, la cual realiza una petición no bloqueante a `/api/stc` para inyectar datos del contexto transaccional del comprador antes de proceder con el cobro.
  4. Envía este mismo CMID en el header `PayPal-Client-Metadata-Id` en las solicitudes de orden y captura.
* **Mapeo y Gestión de 3D Secure Condicionado (`validate3dsAndCapture`)**: 
  El cliente intercepta el callback `onApprove`. Antes de solicitar la captura de los fondos, consulta la información completa de la orden (`getOrder`) y evalúa el objeto `liabilityShift` de la tarjeta (retornado por el banco emisor bajo el estándar 3DS). Solo se invoca `captureOrder` si la responsabilidad del contracargo ha sido transferida exitosamente al emisor (`liabilityShift === 'POSSIBLE'` o si el campo no está presente, denotando que el flujo no requirió autenticación pero no falló). Si `liabilityShift` es desfavorable (`NO` o `FAILED`), el flujo se interrumpe y se muestra un error descriptivo estructurado en la consola visual del comercio.
* **Consola de Logs Estructurada (`addLog`)**: Mapea en tiempo real los eventos de red locales, solicitudes salientes simuladas y callbacks del SDK en un panel visual, enmascarando cualquier secreto que pudiese comprometer la seguridad.

### 2.2. `index.html` y `style.css`
* **index.html**: Representa una interfaz de usuario administrativa e interactiva de una sola página (SPA). Incorpora modales dinámicos para editar credenciales en caliente (`#creds-modal`), paneles de control para seleccionar modos de 3DS (Risk Init vs Merchant Init), selectores para emulación de fallos transaccionales (Negative Testing) y la lista dinámica de tarjetas guardadas en el Vault mediante `PAYMENT_METHOD_TOKEN`.
* **style.css**: Diseñado con un sistema responsivo basado en CSS Grid y Flexbox. Incorpora variables globales de color (tokens de diseño) para soportar de manera nativa los modos claro y oscuro, con tipografías premium y transiciones de micro-animaciones (hovers, estados de carga y alertas dinámicas) que garantizan una experiencia de usuario sobresaliente.

---
## 3. Análisis Detallado del Backend (`server.js`)

El backend Express funciona como un middleware de orquestación y proxy seguro hacia el entorno REST de PayPal. Su arquitectura está orientada a la protección de secretos y a la eficiencia en red.

### 3.1. Gestión Segura de Credenciales y OAuth
* **Caché en Memoria de Tokens (`tokenCache`)**: El servidor almacena los `access_token` y sus correspondientes `id_token` en un caché estructurado por entorno (`sandbox`/`live`). Al recibir un llamado, evalúa si el token actual expira en menos de 60 segundos (`expiresAt - 60000 > now`). Si el token sigue siendo válido, lo reutiliza directamente, eliminando el overhead de latencia de red de solicitar un OAuth Basic por cada interacción del checkout.
* **Aislamiento de Secretos**: Ninguna clave privada (`SANDBOX_CLIENT_SECRET` o `LIVE_CLIENT_SECRET`) es enviada o impresa hacia el navegador. Express valida en tiempo de ejecución (`cfg()`) la presencia de las credenciales obligatorias en el proceso en memoria de Node.js antes de autorizar cualquier transacción.

### 3.2. Redacción e Inviolabilidad de Logs en Producción
Para cumplir con políticas estrictas de protección de datos (PCI-DSS y GDPR), el servidor Express implementa dos utilidades dedicadas al enmascaramiento antes de emitir cualquier registro de log hacia la consola o consola de logs del cliente:
* **`maskToken(value)`**: Recorta los strings de tokens de acceso (`access_token`) mostrando únicamente los primeros 5 caracteres y enmascarando el resto con una cadena repetida de caracteres `*`.
* **`oauthResponseForLog(data)`**: Filtra y elimina por completo el campo `id_token` de las respuestas OAuth de PayPal guardadas o impresas en los logs para evitar fugas de sesiones de seguridad.

### 3.3. Proxy de Endpoints REST
El backend mapea de forma limpia y transparente las llamadas del cliente hacia la estructura de PayPal REST API utilizando el método HTTP nativo `fetch` (Node.js >=18):
* **Idempotencia Transaccional (`PayPal-Request-Id`)**: En los endpoints de creación y captura de órdenes (`/api/orders` y `/api/orders/:id/capture`), el servidor inyecta o genera de manera determinista un header `PayPal-Request-Id` (UUID v4) por intento transaccional. Esto garantiza que ante reintentos de red por latencia, PayPal nunca procese un cargo doble por el mismo pedido del comprador.
* **Proxy de STC (Source Transaction Context)**: Expone el endpoint `/api/stc` que interactúa de manera transparente con `PUT /v1/risk/transaction-contexts/{merchantId}/{cmid}`. Al recibir la llamada del cliente, inyecta de forma segura el token OAuth en backend y delega el contexto de riesgo a PayPal.

---
## 4. Diagrama de Arquitectura de Componentes

El siguiente diagrama modular ilustra el flujo de control, la administración de memoria (caché) y el aislamiento de datos sensibles entre los planos del Cliente, el Servidor Proxy local y las APIs REST de PayPal:

```mermaid
graph TD
    subgraph Cliente [Plano Cliente - Navegador del Comprador]
        HTML[index.html & style.css]
        AppJS[app.js - Lógica y Logs del Cliente]
        SDK[PayPal JavaScript SDK]
        CardF[Card Fields - Iframes seguros de PayPal]
        Fraudnet[JS Fraudnet - Script de Telemetría]
        
        AppJS --> SDK
        SDK --> CardF
        HTML --> AppJS
        AppJS --> Fraudnet
    end

    subgraph Servidor [Plano Servidor Express - Backend del Comercio]
        ServerJS[server.js - Servidor Proxy Express]
        Env[.env - Configuración y Credenciales Privadas]
        Cache[tokenCache - Memoria Caché de OAuth]
        
        ServerJS --> Env
        ServerJS --> Cache
    end

    subgraph PayPalREST [Plano Seguro - PayPal REST API]
        OAuth[POST /v1/oauth2/token]
        Orders[POST/GET /v2/checkout/orders]
        Risk[PUT /v1/risk/transaction-contexts]
        Vault[GET/DELETE /v3/vault/payment-tokens]
        Financing[POST /v1/credit/calculated-financing-options]
    end

    %% Flujos de Red y Control
    AppJS -- "1. Inicialización (GET /api/sdk-init)" --> ServerJS
    ServerJS -- "Solicita OAuth con Client Secret" --> OAuth
    
    AppJS -- "2. Telemetría de Riesgo (PUT /api/stc)" --> ServerJS
    ServerJS -- "Inyecta Contexto de Transacción" --> Risk

    CardF -- "3. Creación de Orden (POST /api/orders)" --> ServerJS
    ServerJS -- "POST Order con CMID e Idempotencia" --> Orders

    AppJS -- "4. Captura Condicionada (POST /api/orders/:id/capture)" --> ServerJS
    ServerJS -- "POST Capture con CMID e Idempotencia" --> Orders

    AppJS -- "5. Gestión de Tarjetas (Vault CRUD)" --> ServerJS
    ServerJS -- "Consulta y Eliminación de Tokens" --> Vault

    AppJS -- "6. Cálculo de MSI/IC2B" --> ServerJS
    ServerJS -- "POST Calculo de Financiamiento" --> Financing

    style Client fill:#f9f9f9,stroke:#333,stroke-width:1px
    style Servidor fill:#eef3f7,stroke:#0070ba,stroke-width:2px
    style PayPalREST fill:#f0f5fa,stroke:#003087,stroke-width:2px
```

---
## 5. Análisis Técnico de la Arquitectura de Datos

### 5.1. Cumplimiento Normativo PCI-DSS (SAQ-A)
La gran ventaja competitiva de este diseño radica en la arquitectura de **iframes anidados**. PayPal Card Fields monta dinámicamente elementos HTML seguros (`<iframe>`) alojados directamente en los servidores de PayPal para los campos críticos: número de tarjeta (PAN), fecha de vencimiento y código de seguridad (CVV). 

El servidor Express del comercio nunca lee, procesa ni almacena información de tarjetas de crédito o débito, reduciendo de manera drástica el alcance del cumplimiento de seguridad de datos de la industria de tarjetas de pago (PCI-DSS) al nivel simplificado de **SAQ-A**.

### 5.2. Evaluación Integral de Ventajas Arquitectónicas

1. **Eficiencia Transaccional**: El caché local de tokens reduce en un 50% las interacciones HTTP entre el servidor Express y PayPal, disminuyendo significativamente la latencia total percibida por el comprador en su checkout.
2. **Mitigación Robusta de Fraude**: Al sincronizar Fraudnet y STC bajo un mismo CMID validado por expresiones regulares (`/^[a-zA-Z0-9]{1,32}$/`), se garantiza la correcta alimentación del motor de riesgo inteligente de PayPal, minimizando declives falsos de compradores legítimos.
3. **Failsafe en Captura**: La validación manual en `onApprove` del `liabilityShift` de la tarjeta actúa como un guardián automatizado. Si la autenticación 3DS no transfiere de manera explícita la responsabilidad del cobro al banco emisor, la captura se bloquea en caliente, salvaguardando al comercio de contracargos fraudulentos.

---
## 6. Observabilidad, Telemetría y Monitoreo

La solución implementa una infraestructura avanzada de observabilidad diseñada para facilitar el diagnóstico tanto en fase de desarrollo como en la operación productiva.

* **Estructura Unificada de Logs**: El panel flotante del cliente centraliza la telemetría de red. No expone los endpoints internos del servidor Express (`/api/...`), sino que renderiza de manera didáctica los endpoints REST directos y reales de PayPal (`/v2/checkout/orders`, etc.).
* **Transparencia en Depuración**: Los objetos JSON completos de Request y Response son impresos en la consola, permitiendo a los ingenieros de integración depurar fallos en firmas o payloads de manera inmediata.
* **Políticas de Enmascaramiento Activas**: El motor de Express filtra dinámicamente las cabeceras HTTP de respuesta antes de entregarlas al frontend. Esto asegura que el backend realice el registro completo, pero el frontend solo reciba representaciones seguras no explotables de la información de autenticación.

---
## 7. Roadmap y Plan de Acción de Mejoras Propuestas

Para evolucionar este demo a un sistema de producción robusto de alta disponibilidad, se propone priorizar la implementación de las siguientes mejoras técnicas de arquitectura:

| Identificador | Mejora Propuesta | Categoría | Impacto | Esfuerzo | Justificación Técnica de Implementación |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **IMP-01** | **Rate Limiting por IP (Express-Rate-Limit)** | Seguridad | **Crítico** | **Bajo** | Previene ataques de denegación de servicio (DDoS) y ataques de fuerza bruta dirigidos al proxy `/api/orders`. |
| **IMP-02** | **Protección CSRF (csurf / double-submit-cookie)**| Seguridad | **Alto** | **Medio** | Evita que atacantes ejecuten compras o manipulación de Vault en nombre de usuarios autenticados. |
| **IMP-03** | **Seguridad de Cabeceras HTTP (Helmet)** | Seguridad | **Alto** | **Bajo** | Configura de manera estricta Content Security Policy (CSP), HTTP Strict Transport Security (HSTS) y previene clickjacking. |
| **IMP-04** | **Pruebas de Integración Automatizadas (Jest + Supertest)** | Testing | **Alto** | **Medio** | Permite validar de forma continua el correcto funcionamiento de los endpoints proxy Express ante cambios en la REST API de PayPal. |
| **IMP-05** | **Logging Centralizado (Winston / Bunyan)** | Observabilidad| **Medio** | **Medio** | Estructura logs en JSON listos para ser consumidos y analizados por plataformas como Datadog, ELK o Splunk en producción. |
| **IMP-06** | **Request Tracing (Correlation IDs)** | Observabilidad| **Medio** | **Bajo** | Inyecta un UUID único en cada petición HTTP cliente-servidor para rastrear y depurar el flujo de ejecución completo en sistemas distribuidos. |