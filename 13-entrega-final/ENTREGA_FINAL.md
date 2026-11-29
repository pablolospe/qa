# Entrega Final: Framework de Automatización de Pruebas

> Documento de referencia para armar el Trabajo Final Integrador (TFI).
> Contiene: consigna completa, checklist de requisitos, mapeo contra lo ya hecho en el curso, estructura propuesta, plan de trabajo e información pendiente.

> [!NOTE]
> **Estado al 29/11:** framework implementado en [`proyecto-final-automation-testing-pablo-lospennato/`](proyecto-final-automation-testing-pablo-lospennato/README.md). 33 tests (19 UI + 14 API) pasando en local. Screenshot en fallo, logging y reporte HTML verificados. Pendiente: git init, commits por rama, push a GitHub (público), verificar GitHub Actions y cargar el link en el Campus.

---

## 1. Datos de la entrega

| Campo | Valor |
|---|---|
| Alumno | Pablo Xavier Lospennato |
| Nombre del repositorio | `proyecto-final-automation-testing-pablo-lospennato` |
| Visibilidad | **Público** en GitHub |
| Sitio UI | [saucedemo.com](https://www.saucedemo.com/) (ya usado en clases 08–11) |
| API | [JSONPlaceholder](https://jsonplaceholder.typicode.com/) (ya usada en clase 12) |
| Fecha límite | **Viernes 4 de diciembre de 2026** |
| Forma de entrega | Cargar el link del repo en el Campus Virtual: [aulasvirtuales.bue.edu.ar](https://aulasvirtuales.bue.edu.ar/) → tarea "Proyecto Final" |
| Soporte | Formulario de Mesa de Ayuda de Talento Tech (problemas de acceso al Campus) |

### Cronograma

| Día | Fecha | Objetivo |
|---|---|---|
| Dom | 29/11 | Definiciones pendientes + estructura base del repo (rama `main`) |
| Lun | 30/11 | POM con `BasePage` + tests UI con datos CSV/JSON |
| Mar | 01/12 | Screenshots al fallar + logging + reporte HTML con capturas |
| Mié | 02/12 | Tests de API (GET, POST, PUT, DELETE, 404, encadenado) |
| Jue | 03/12 | GitHub Actions + README final + corrida completa limpia → **cargar en el Campus** |
| Vie | 04/12 | Margen de seguridad. Verificar que el repo sea público y el link funcione |

> [!IMPORTANT]
> Objetivo: cargar la entrega el jueves 03/12 a la noche, no el viernes a último momento.

---

## 2. Objetivo

Desarrollar un framework de automatización de pruebas en **Python** que combine todo lo visto en el curso:

- **Selenium WebDriver** para pruebas de UI.
- **Requests** para pruebas de API.
- **Page Object Model (POM)** para estructurar el código.
- **Reportes visuales** (HTML + logs + screenshots) que faciliten interpretar los resultados.

---

## 3. Tecnologías obligatorias

- [ ] Python (lenguaje principal)
- [ ] Pytest (framework de testing)
- [ ] Selenium WebDriver (UI)
- [ ] Requests (API)
- [ ] Git (control de versiones)
- [ ] GitHub (repositorio)

Complementos que vamos a usar: `pytest-html` (reportes), `webdriver-manager` (driver de Chrome), `pytest-check` (asserts múltiples, ya usado en clase 12).

---

## 4. Checklist de requisitos

Leyenda: **[OBL]** obligatorio · **[OPC]** opcional

### 4.1 Organización del código [OBL]

- [ ] Estructura clara de directorios (`pages/`, `tests/`, `utils/`, `data/`, etc.)
- [ ] Patrón Page Object Model en las pruebas de UI
- [ ] Buenas prácticas y comentarios descriptivos
- [ ] Nombres significativos de variables, métodos y clases

### 4.2 Pruebas de UI con Selenium [OBL]

**Casos de prueba**

- [ ] Mínimo **5 casos de prueba** sobre un sitio demo
- [ ] Cubrir **flujos completos** (login, navegación, añadir al carrito, checkout)
- [ ] Al menos **1 escenario negativo** (p. ej. login con credenciales inválidas)

**Datos de prueba**

- [ ] Parametrización para correr con distintos conjuntos de datos
- [ ] Lectura desde **fuentes externas** (CSV, JSON)

**Page Object Model**

- [ ] Una clase por cada página automatizada
- [ ] Métodos que representen acciones de la página
- [ ] Lógica de test separada de la lógica de interacción

**Screenshots**

- [ ] Captura automática cuando un test **falla**
- [ ] Nombre descriptivo con **fecha/hora + nombre del test**

### 4.3 Pruebas de API con Requests [OBL]

**Endpoints**

- [ ] Mínimo **3 casos de prueba** sobre una API pública
- [ ] Cubrir **GET, POST y DELETE**

**Validación de respuestas**

- [ ] Verificar códigos de estado HTTP
- [ ] Validar estructura y contenido del JSON
- [ ] Assertions para distintos escenarios (éxito, error, p. ej. 404)

**Encadenamiento** [OPC]

- [ ] Flujo donde una petición depende de otra (crear recurso → obtenerlo)

### 4.4 Reportes [OBL]

**HTML**

- [ ] Pytest configurado para generar reporte HTML
- [ ] Muestra tests ejecutados, estado (passed/failed) y duración
- [ ] Incluye **screenshots embebidos** de los tests fallidos

**Logging**

- [ ] Sistema de logging que registre pasos clave
- [ ] Nivel de detalle suficiente para depurar (archivo de log persistente)

### 4.5 CI/CD con GitHub Actions [OPC]

- [ ] Workflow que corra los tests en cada `push`
- [ ] Reportes subidos como **artefactos** de la ejecución

### 4.6 Control de versiones y documentación [OBL]

**Repositorio**

- [ ] Proyecto subido a GitHub (público)
- [ ] Historial de commits que documente el progreso
- [ ] Uso de **ramas** por funcionalidad, luego merge a `main`

**README.md** debe explicar:

- [ ] Propósito del proyecto
- [ ] Tecnologías utilizadas
- [ ] Estructura del proyecto
- [ ] Cómo instalar dependencias
- [ ] Cómo ejecutar las pruebas
- [ ] Cómo interpretar los reportes generados

### 4.7 Funcionalidad esperada [OBL]

- [ ] Todas las pruebas corren de manera consistente
- [ ] Tests **independientes** entre sí (la falla de uno no afecta a otros)
- [ ] Reportes con información clara
- [ ] Estructura que facilite agregar nuevas pruebas

---

## 5. Mapeo contra lo hecho en el curso

Qué se puede reutilizar de cada carpeta y qué falta construir.

| Requisito                                       | Estado                 | Referencia en el curso                                                  | Observación                                                                                                                       |
| ----------------------------------------------- | ---------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Fixture `driver` (setup/teardown)             | ✅ Existe              | [11-dev_POM/conftest.py](../11-dev_POM/Prelab30-09qa/conftest.py)        | Hay un fixture duplicado dentro de `test_saucedemo.py`; unificar en `conftest.py`                                              |
| POM: Login, Inventory, Cart, Checkout, Overview | ✅ Existe              | [11-dev_POM/pages/](../11-dev_POM/Prelab30-09qa/pages/)                  | Falta `BasePage` para no repetir `find_element`/waits; normalizar nombres de archivo a `snake_case`                          |
| Esperas explícitas                             | ✅ Existe              | [09-/utils/helpers.py](../09-/utils/helpers.py), `CheckoutOverview.py` | Mover a `BasePage`                                                                                                               |
| Datos desde CSV y JSON                          | ✅ Existe              | [11-dev_POM/data/](../11-dev_POM/Prelab30-09qa/data/)                    | Las funciones de lectura están dentro del test; mover a `utils/data_loader.py`                                                  |
| Parametrización (`@pytest.mark.parametrize`) | ✅ Existe              | `test_compra_completa`, `test_login_exitoso` (clase 11)             | —                                                                                                                                 |
| Flujo completo de checkout                      | ✅ Existe              | `test_compra_completa` (clase 11)                                     | —                                                                                                                                 |
| Login negativo                                  | ⚠️ Comentado         | `test_login_incorrecto` (clase 11, comentado)                         | Reactivar y validar el texto del mensaje de error. Agregar `locked_out_user`                                                     |
| Tests de catálogo y carrito                    | ⚠️ Comentados        | clase 11 y [09-/tests/](../09-/tests/)                                   | Reactivar y pasar a POM                                                                                                            |
| Reporte HTML (`pytest-html`)                  | ✅ Existe              | [11-dev_POM/pytest.ini](../11-dev_POM/Prelab30-09qa/pytest.ini)          | Falta embeber screenshots                                                                                                          |
| `requirements.txt`                            | ✅ Existe              | [09-/requirements.txt](../09-/requirements.txt)                          | Agregar `requests` y `pytest-check`                                                                                            |
| API: GET / POST                                 | ✅ Existe              | [12-metodos-http/](../12-metodos-http/)                                  | Validación de estructura parcial                                                                                                  |
| API: DELETE                                     | ⚠️ Función sin test | `eliminar_publicacion()` en `metodo_http.py`                        | Falta el test                                                                                                                      |
| API: escenario de error                         | ❌ Falta               | —                                                                      | p. ej. `GET /posts/9999` → 404                                                                                                  |
| API: encadenamiento                             | ❌ Falta               | —                                                                      | JSONPlaceholder no persiste datos: el POST devuelve `id: 101` pero un GET posterior da 404. Hay que documentarlo o usar otra API |
| Screenshots al fallar                           | ❌ Falta               | —                                                                      | Hook `pytest_runtest_makereport` en `conftest.py`                                                                              |
| Logging                                         | ❌ Falta               | —                                                                      | Módulo `utils/logger.py` + `log_file` en `pytest.ini`                                                                       |
| GitHub Actions                                  | ❌ Falta               | —                                                                      | Chrome headless en `ubuntu-latest`                                                                                               |
| Ramas + historial de commits                    | ⚠️ Parcial           | El repo de clase 11 tiene rama `dev_POM`                              | Repo nuevo con ramas por feature                                                                                                   |
| README completo                                 | ⚠️ Parcial           | [11-dev_POM/README.md](../11-dev_POM/Prelab30-09qa/README.md)            | Falta sección API, logs, screenshots e interpretación de reportes                                                                |

---

## 6. Estructura de proyecto propuesta

```text
proyecto-final-automation-testing-pablo-lospennato/
├── .github/
│   └── workflows/
│       └── tests.yml            # CI: corre pytest en cada push y sube reportes
├── config/
│   └── settings.py              # URLs base, timeouts, flag headless
├── data/
│   ├── usuarios_login.csv       # Casos de login (válidos e inválidos)
│   ├── datos_checkout.json      # Datos de compra para el checkout
│   └── api_posts.json           # Payloads para POST/PUT
├── pages/
│   ├── base_page.py             # Métodos comunes: click, escribir, esperar
│   ├── login_page.py
│   ├── inventory_page.py
│   ├── cart_page.py
│   ├── checkout_page.py
│   └── checkout_overview_page.py
├── api/
│   └── posts_client.py          # Cliente Requests para /posts
├── tests/
│   ├── ui/
│   │   ├── test_login.py
│   │   ├── test_inventory.py
│   │   ├── test_cart.py
│   │   └── test_checkout.py
│   └── api/
│       └── test_posts.py
├── utils/
│   ├── data_loader.py           # Lectura de CSV/JSON
│   ├── logger.py                # Configuración de logging
│   └── screenshot.py            # Captura con nombre test + timestamp
├── reports/                     # Generado: reporte.html, screenshots/, logs/
├── conftest.py                  # Fixtures (driver, api) + hook de screenshots
├── pytest.ini                   # addopts, markers, logging
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 7. Casos de prueba planificados

### 7.1 UI (SauceDemo)

| ID    | Test                                                                          | Tipo               | Datos                |
| ----- | ----------------------------------------------------------------------------- | ------------------ | -------------------- |
| UI-01 | Login exitoso redirige a `/inventory.html` y muestra "Products"             | Positivo           | CSV (parametrizado)  |
| UI-02 | Login con credenciales inválidas muestra mensaje de error                    | **Negativo** | CSV (parametrizado)  |
| UI-03 | Login con `locked_out_user` muestra "Sorry, this user has been locked out." | **Negativo** | CSV                  |
| UI-04 | Inventario: título, productos visibles, menú y filtro presentes             | Positivo           | —                   |
| UI-05 | Ordenar productos por precio (low → high)                                    | Positivo           | —                   |
| UI-06 | Agregar producto → badge del carrito = 1 → producto en carrito              | Positivo           | —                   |
| UI-07 | Checkout completo → "Thank you for your order!"                              | Positivo (E2E)     | JSON (parametrizado) |
| UI-08 | Checkout sin código postal → "Error: Postal Code is required"               | **Negativo** | JSON                 |

### 7.2 API (JSONPlaceholder)

| ID     | Test                                                                  | Método    | Validaciones                          |
| ------ | --------------------------------------------------------------------- | ---------- | ------------------------------------- |
| API-01 | Listar posts                                                          | GET        | 200, lista no vacía, claves y tipos  |
| API-02 | Obtener post por id                                                   | GET        | 200, `id` correcto, estructura      |
| API-03 | Post inexistente                                                      | GET        | **404**, body vacío            |
| API-04 | Crear post                                                            | POST       | 201, eco del payload, `id` generado |
| API-05 | Actualizar post                                                       | PUT        | 200, campos modificados               |
| API-06 | Eliminar post                                                         | DELETE     | 200                                   |
| API-07 | Encadenado: obtener usuario → listar sus posts → validar `userId` | GET → GET | [OPC]                                 |

> **Nota sobre API-07:** se propone encadenar sobre recursos existentes (usuario → posts) porque JSONPlaceholder no persiste los POST. Alternativa: usar una API con persistencia real (p. ej. Restful-Booker) si el docente lo exige literalmente como "crear y luego obtener".

---

## 8. Plan de trabajo por ramas

Cada fila es una rama que se mergea a `main` al terminar. Los commits los hace el alumno.

| # | Rama                            | Contenido                                                                             |
| - | ------------------------------- | ------------------------------------------------------------------------------------- |
| 1 | `main`                        | Estructura base, `requirements.txt`, `.gitignore`, `pytest.ini`, README inicial |
| 2 | `feature/pom`                 | `BasePage` + migración de los Page Objects de la clase 11                          |
| 3 | `feature/ui-tests`            | Tests UI-01 a UI-08 + `data_loader` + CSV/JSON                                      |
| 4 | `feature/screenshots-logging` | Hook de screenshots, `logger.py`, integración en reporte HTML                      |
| 5 | `feature/api-tests`           | Cliente de API + tests API-01 a API-07                                                |
| 6 | `feature/ci`                  | Workflow de GitHub Actions con artefactos                                             |
| 7 | `docs/readme`                 | README final con interpretación de reportes                                          |

---

## 9. Comandos de referencia

```bash
# Entorno
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Ejecución
pytest                      # todo + reporte HTML
pytest -m ui                # solo UI
pytest -m api               # solo API
pytest tests/ui/test_login.py -v

# Reporte
open reports/reporte.html
```

---

## 10. Información pendiente

Antes de empezar a codear necesito confirmar:

1. ~~Nombre del repo~~ → `proyecto-final-automation-testing-pablo-lospennato` (avisar si querés incluir `xavier`).
2. ~~Fecha límite~~ → confirmada: viernes 04/12/2026, vía Campus Virtual.
3. **Clases sin subir:** ¿hay contenido de clases posteriores a la 12 (logging, screenshots, GitHub Actions, reportes) con alguna forma específica en que el docente lo haya enseñado? Conviene seguir esa forma.
4. **Modelo de entrega (PDF adjunto):** el PDF corresponde a una entrega de **QA manual** (Talento Lab: storytelling, user stories, plan de pruebas, Jira/Zephyr, métricas). No coincide con esta consigna de automatización. ¿Es el modelo correcto o hay otro? ¿Piden además algún documento aparte del repo?
5. **Ubicación del proyecto:** ¿lo armamos dentro de `13-entrega-final/` y después lo subís como repo independiente, o preferís otra carpeta?
6. **Opcionales:** ¿vamos con GitHub Actions y encadenamiento de API? (Recomendado: suman y el costo es bajo.)
