# 💳 PayPal Advanced Credit and Debit Cards (ACDC) — Server-Side Demo

[![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A5%2018.x-green.svg?style=flat-square&logo=node.js)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.x-blue.svg?style=flat-square&logo=express)](https://expressjs.com/)
[![PayPal SDK](https://img.shields.io/badge/PayPal-SDK-cyan.svg?style=flat-square&logo=paypal)](https://developer.paypal.com/)


Demo de **PayPal Advanced Credit and Debit Card (ACDC)** convertida a una robusta arquitectura server-side. El navegador renderiza e interactúa con la experiencia de checkout mediante **PayPal Card Fields**, pero las credenciales sensibles, el proceso de autenticación OAuth, el almacenamiento de `access_token` en memoria y las llamadas REST de negocio se administran de forma totalmente segura desde el servidor Express (Backend).

> [!NOTE]
> La guía técnica e instrucciones completas paso a paso para integradores se encuentran detalladas en la carpeta **Documentation and Skill** en español (`Documentation and Skill/HOWTOINTEGRATE.md`) y en inglés (`Documentation and Skill/HOWTOINTEGRATE_EN.md`).

---

## 🚀 Ventajas Clave del Enfoque Server-Side

* **Seguridad Máxima (PCI-DSS Compliance):** El `CLIENT_SECRET` y los `access_token` nunca se exponen al navegador. El PAN (número de tarjeta) y el CVV no tocan el backend del comercio; viajan directamente a PayPal embebidos de manera segura mediante iframes generados por los Card Fields.
* **Sesión Segura con `id_token`:** El servidor Express genera dinámicamente un token de inicialización (`idToken` o `data-sdk-client-token`) de corta duración que permite al SDK de PayPal autenticar y autorizar la sesión del cliente de forma segura.
* **Control Completo de Negocio:** La creación y captura de las órdenes se realiza desde tu backend, permitiéndote inyectar metadatos adicionales, realizar validaciones internas (p. ej., control de stock, base de datos) antes de proceder con el cobro final.
* **Gestión Inteligente de Tokens:** Implementa un caché en memoria a nivel servidor para el `access_token` con renovación automática antes de que expire (con margen de 60 segundos), optimizando los tiempos de respuesta del checkout.

---

## 🗺️ Diagrama de Secuencia e Interacción

El siguiente diagrama detalla la arquitectura de integración y el flujo secuencial de llamadas de extremo a extremo (End-to-End) entre el navegador del comprador, tu servidor Express y los servidores seguros de PayPal:

```mermaid
sequenceDiagram
    autonumber
    actor Comprador as Comprador (Navegador)
    participant Server as Servidor Express (Comercio)
    participant PayPal as PayPal REST API

    Note over Comprador: Genera CMID único para la sesión del checkout
    Comprador->>Comprador: Inyecta script de Fraudnet con CMID
    Comprador->>Server: GET /api/sdk-init?env=sandbox
    activate Server
    Server->>PayPal: POST /v1/oauth2/token (client_credentials + id_token)
    activate PayPal
    PayPal-->>Server: 200 OK (access_token + id_token)
    deactivate PayPal
    Server-->>Comprador: Devuelve clientId, merchantId & idToken (sin access_token!)
    deactivate Server

    Comprador->>Comprador: Carga PayPal JS SDK con idToken y CMID
    Comprador->>Comprador: Renderiza los elementos PayPal Card Fields (iframes)

    Note over Comprador: Comprador ingresa su tarjeta y da clic en "Pagar"

    rect rgba(0, 112, 186, 0.15)
        Note over Comprador, PayPal: 14. Set Transaction Context (STC) - No bloqueante
        Comprador->>Server: PUT /api/stc (env, cmid, additionalData)
        activate Server
        Server->>PayPal: PUT /v1/risk/transaction-contexts/{merchantId}/{cmid}
        activate PayPal
        PayPal-->>Server: 200 OK / 204 No Content
        deactivate PayPal
        Server-->>Comprador: 200 OK (Completa STC)
        deactivate Server
    end

    Comprador->>Server: POST /api/orders (env, payload, cmid, requestId)
    activate Server
    Server->>PayPal: POST /v2/checkout/orders (con OAuth bearer + metadata headers)
    activate PayPal
    PayPal-->>Server: 201 Created (Devuelve Order ID)
    deactivate PayPal
    Server-->>Comprador: Devuelve objeto de la Orden
    deactivate Server

    Note over Comprador: Ejecuta flujo 3DS (interacción bancaria si aplica)
    Comprador->>Comprador: Callback onApprove (Extrae el liabilityShift)
    
    alt liabilityShift es favorable (POSSIBLE o undefined)
        Comprador->>Server: POST /api/orders/:id/capture (env, cmid, requestId)
        activate Server
        Server->>PayPal: POST /v2/checkout/orders/:id/capture
        activate PayPal
        PayPal-->>Server: 201 Captured / Completed (Pago exitoso)
        deactivate PayPal
        Server-->>Comprador: Confirma el éxito del pago
        deactivate Server
    else liabilityShift es desfavorable (NO o FAILED)
        Comprador->>Comprador: Detiene el flujo (Declina el cargo por seguridad)
    end
```

---

## 🛠️ Requisitos del Entorno

1. **Node.js**: Versión 18 o superior instalada.
2. **Credenciales de PayPal**: Acceso al panel de desarrollador de PayPal para obtener credenciales Sandbox (y opcionalmente de producción/Live).
3. **Características Habilitadas**: Asegúrate de que la cuenta PayPal utilizada tenga habilitadas las capacidades requeridas: ACDC/Card Fields, Vault v3, Installments/IC2B, STC (Source Transaction Context) y 3D Secure.

---

## 📥 Instalación y Configuración (Zero-Config)

El proyecto está diseñado con un enfoque de **Configuración Cero** para que cualquier desarrollador pueda probarlo en menos de un minuto:

### 1. Instalar Dependencias
Instala los paquetes necesarios en el directorio raíz:
```bash
npm install
```

### 2. ¡Iniciar y Listo! 🚀
No necesitas crear ni configurar ningún archivo `.env` para empezar. Al ejecutar el servidor por primera vez:
```bash
npm start
```
El backend detectará de forma automática la ausencia del archivo `.env` y **generará uno nuevo de manera automática** con credenciales de Sandbox seguras y listas para usar.

---

## ⚙️ Personalización de Credenciales (100% Desde la Interfaz Web)

¡No necesitas abrir ningún editor de texto ni modificar manualmente archivos de configuración! Si deseas probar el checkout utilizando **tus propias credenciales** de desarrollador de PayPal (Sandbox o Live):

1. Abre la interfaz web en tu navegador (`http://localhost:3000`).
2. Haz clic en el botón **CREDS** en la barra de control superior.
3. Introduce tus credenciales de Sandbox y/o Live (Client ID, Client Secret, Merchant ID y Customer ID).
4. Haz clic en **Save**.

El frontend enviará esta configuración de forma segura a tu servidor local, el cual **reescribirá y actualizará automáticamente el archivo `.env` por ti**, aplicará los cambios en memoria al instante y recargará la interfaz web con tus propias credenciales listas para operar.

> [!WARNING]
> Recuerda que el archivo `.env` autogenerado almacena localmente estas credenciales. NUNCA expongas o subas este archivo a repositorios públicos de GitHub. El archivo ya se encuentra protegido de forma segura dentro del `.gitignore`.



---

## 🖥️ Ejecución y Desarrollo

Inicia el proyecto en modo estándar:
```bash
npm start
```

Inicia el proyecto en modo desarrollo con recarga automática de Node (Node >=18 nativo `--watch`):
```bash
npm run dev
```

Una vez en ejecución, abre tu navegador favorito y accede a:
```text
http://localhost:3000
```

*Nota: Si el puerto 3000 ya está en uso, puedes cambiar la variable `PORT` en tu archivo `.env` o definirla al ejecutar el comando:*
```bash
PORT=3001 npm start
```

---

## 📂 Estructura de Directorios

```text
.
├── .env.example               # Plantilla de configuración de variables de entorno
├── .gitignore                 # Reglas de exclusión de Git (p. ej. .env, node_modules)
├── README.md                  # Esta documentación detallada
├── server.js                  # Servidor proxy Express y puente seguro con PayPal REST APIs
├── package.json               # Configuración de dependencias y scripts de ejecución
├── Documentation and Skill/   # Guías avanzadas, esquemas PDF y archivo de entrenamiento .skill
└── public/                    # Archivos frontend públicos servidos al cliente
    ├── index.html             # Interfaz web de checkout y panel de administración
    ├── style.css              # Estilos UI modernos, panel flotante y modo oscuro
    └── app.js                 # Manejo del SDK de PayPal, componentes de Card Fields y consola de logs
```

---

## 🔌 Mapeo de Endpoints Proxificados

El frontend nunca interactúa directamente con los servidores de PayPal. Para máxima seguridad, se comunican exclusivamente con las rutas locales creadas en tu servidor Express:

| Método | Ruta Servidor Express | Acción de Backend (PayPal API) | Propósito de Integración |
| :---: | :--- | :--- | :--- |
| **GET** | `/api/sdk-init` | `POST /v1/oauth2/token` | Intercambio seguro de credenciales para obtener un `id_token` efímero del SDK. |
| **POST** | `/api/orders` | `POST /v2/checkout/orders` | Creación de órdenes de compra con CMID/Fraudnet e idempotencia. |
| **GET** | `/api/orders/:id` | `GET /v2/checkout/orders/:id` | Consulta de la información completa del estado actual de una orden. |
| **POST** | `/api/orders/:id/capture` | `POST /v2/checkout/orders/:id/capture` | Captura final del cobro condicionado basado en `liabilityShift`. |
| **PUT** | `/api/stc` | `PUT /v1/risk/transaction-contexts/...` | Inyección de datos de contexto transaccional en tiempo real para mitigar fraudes. |
| **GET** | `/api/vault/payment-tokens` | `GET /v3/vault/payment-tokens` | Recupera listado de tarjetas previamente guardadas asociadas al `customer_id`. |
| **DELETE** | `/api/vault/payment-tokens/:id`| `DELETE /v3/vault/payment-tokens/:id`| Elimina permanentemente del Vault de PayPal una tarjeta guardada. |
| **POST** | `/api/financing-options` | `POST /v1/credit/calculated-financing-options`| Evalúa y expone opciones de crédito (MSI / IC2B) para tarjetas guardadas. |
| **GET** | `/api/health` | *(Respuesta Local)* | Verificación de estado de respuesta del servidor backend. |

---

## ⚡ Funcionalidades Integradas

* **Pago Directo (Card Fields):** Experiencia premium y responsiva de llenado con validación local integrada.
* **Vault-With-Purchase (Guardar Tarjeta):** Consentimiento dinámico mediante checkbox para almacenar de forma segura la tarjeta del comprador en PayPal.
* **Pago con Token Almacenado:** Recuperación instantánea de tarjetas del Vault permitiendo un checkout ágil en un solo clic.
* **Esquema de Meses Sin Intereses (MSI / MCI):** Simulación automática y soporte de cuotas calculadas (IC2B / Meses Con Intereses) y MSI en tarjetas elegibles de México.
* **3D Secure Condicionado (3DS):**
  * `Risk Init`: Evaluado por el motor de riesgo inteligente de PayPal.
  * `Merchant Init`: Forzando `SCA_ALWAYS` en el payload transaccional para cumplir directivas europeas o de alta seguridad.
* **Mitigación Avanzada de Fraudes:** Integración de componentes JavaScript de Fraudnet en conjunción con el paso opcional de Transaction Context (STC) antes de la orden.

---

## 🎛️ Panel de Control y Herramientas Didácticas para Merchants

Para acelerar el aprendizaje de los desarrolladores y la demostración ante comercios (Merchants), la interfaz gráfica incluye una suite interactiva de herramientas en tiempo real:

1. **🚀 Tour Guiado de Arquitectura (Interactive Tour):** Un flujo secuencial animado e interactivo directo en la UI que guía al desarrollador paso a paso a través del ciclo de vida del checkout (desde la inyección de Fraudnet hasta la captura final), mostrando visualmente la relación entre el navegador, el servidor y las APIs de PayPal.
2. **📝 Editor de Payload JSON en Caliente (Hot JSON Editor):** Panel interactivo con validación de sintaxis en tiempo real para modificar los cuerpos de las peticiones REST (como `/api/orders` y `/api/stc`) antes de ejecutarlas, permitiendo a los desarrolladores experimentar inmediatamente con distintos parámetros transaccionales.
3. **🧪 Selector Ampliado de Negative Testing Sandbox:** Selector moderno de escenarios preconfigurados que aprovecha las cabeceras `PayPal-Mock-Response` para simular al instante estados críticos en Sandbox, tales como:
   * Fondos insuficientes (`INSTRUMENT_DECLINED`)
   * Tarjetas expiradas o números inválidos
   * Requerimientos explícitos de 3D Secure / Desafío Bancario (`SCA_ALWAYS` / `3DS Required`)
   * Errores de validación de negocio y disputas
4. **📊 Consola de Logs Categorizada e Interactiva:** Consola en tiempo real en la parte inferior de la pantalla que captura y organiza el flujo de peticiones. Permite:
   * Filtrar dinámicamente por categoría específica (**STC**, **Fraudnet**, **ACDC/Checkout**, **Generales**).
   * Ver cabeceras y payloads enmascarados de forma segura (PCI-DSS compliant).
   * Exportar el historial completo de logs en un archivo `.json` descargable para su posterior diagnóstico.
5. **⚡ Escenarios de Configuración Rápida:** Botones pre-configurados para cargar instantáneamente flujos de prueba típicos (Básico, Vaulting y 3DS Merchant-Init) reduciendo la fricción en pruebas manuales.


---

## 🛡️ Políticas de 3DS y `liabilityShift`

La seguridad y protección del comercio frente al fraude por contracargos es vital. El flujo integrado en el checkout valida la responsabilidad del pago en el evento `onApprove` consultando la orden creada:

* **Captura Exitosa:** Solo se procede a llamar al endpoint local de captura si el objeto `liabilityShift` de la tarjeta en PayPal es **`POSSIBLE`** (el banco del emisor valida exitosamente la transacción 3DS) o si se encuentra ausente (`undefined`, donde el flujo no requirió autenticación pero no está marcado como desfavorable).
* **Detención del Checkout:** Si `liabilityShift` devuelve **`NO`** o **`FAILED`**, el flujo de captura es bloqueado inmediatamente por el cliente/servidor previniendo el riesgo de fraude.

---

## 🔍 Guías de Diagnóstico y Salud de Código

Asegura que tu entorno local esté funcionando de manera óptima utilizando estas utilidades rápidas integradas:

### 1. Validación de Sintaxis
Verifica que las definiciones lógicas y los archivos estructurales de tu Node.js no contengan errores de sintaxis en tiempo de ejecución:
```bash
node --check server.js
node --check public/app.js
```

### 2. Auditoría de Seguridad de Dependencias
Audita tu árbol de paquetes instalados para mitigar vulnerabilidades y fallos de librerías de terceros:
```bash
npm audit --audit-level=moderate
```

### 3. Prueba Rápida de Conexión del Servidor
Comprueba si el servidor local Express responde correctamente mediante solicitudes HTTP de salud:
```bash
curl -i http://localhost:3000/api/health
```

### 4. Prueba Segura del Flujo de Autenticación
Simula la inicialización del backend para confirmar si el intercambio OAuth con PayPal es exitoso y retorna todos los datos y tokens (sin imprimir los tokens crudos en consola por razones de seguridad):
```bash
curl -s http://localhost:3000/api/sdk-init?env=sandbox | node -e \
  "const d=JSON.parse(require('fs').readFileSync(0,'utf8')); \
   console.log({status: 200, hasClientId: Boolean(d.clientId), hasMerchantId: Boolean(d.merchantId), hasIdToken: Boolean(d.idToken)})"
```

---

## 🛡️ Notas de Cumplimiento Normativo (PCI-DSS)

> [!IMPORTANT]
> * **Separación de Responsabilidades:** Los números de tarjeta primaria (PAN), fecha de expiración y CVV se capturan dentro de elementos iframe individuales generados de forma nativa por PayPal. Tu base de datos y tu servidor nunca procesan o leen estos valores directamente, ayudándote a simplificar al máximo el nivel de autocuestionario de cumplimiento PCI (SAQ-A).
> * **Comunicaciones en Producción:** Asegúrate de ejecutar este código exclusivamente sobre protocolos HTTPS cifrados cuando pases al entorno de producción/Live.
> * **Caché y Redacción de Logs:** El servidor Express incorpora filtros para enmascarar tokens de autorización, credenciales de secrets en archivos de registro (logs) del terminal y enmascarado del token de acceso (`access_token`) mostrando solo los primeros 5 caracteres representativos.
