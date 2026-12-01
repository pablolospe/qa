
# Guía de Estudio y Recorrido del Proyecto Final

> Mapa técnico para entender **cada archivo, patrón y decisión** del framework [proyecto-final-automation-testing-pablo-lospennato](proyecto-final-automation-testing-pablo-lospennato/README.md).
> Pensado para leer el código en orden, practicar con ejercicios cortos y poder explicarlo en una presentación o entrevista técnica.

---

## 1. Mapa general: qué pasa cuando corrés `pytest`

Antes de abrir archivos sueltos, entendé el flujo completo de una ejecución:

```text
pytest
  │
  ├─ 1. Lee pytest.ini
  │     ├── agrega la raíz al pythonpath (para importar pages/, api/, utils/, config/)
  │     ├── busca tests en tests/
  │     ├── activa reporte HTML (reports/reporte.html) y log (reports/logs/ejecucion.log)
  │     └── registra los markers (ui, api, negativo)
  │
  ├─ 2. Carga conftest.py
  │     ├── registra fixtures (driver, usuario_logueado, posts_client)
  │     └── registra el hook pytest_runtest_makereport (screenshots si falla un test UI)
  │
  ├─ 3. Recolecta los tests (tests/ui/ y tests/api/)
  │     └── ejecuta utils/data_loader.py para armar los casos de @pytest.mark.parametrize
  │
  ├─ 4. Ejecuta cada test de forma independiente
  │     ├── UI:  conftest abre Chrome -> test usa Pages -> Pages usan BasePage -> conftest cierra Chrome
  │     │        (si falla -> hook guarda PNG en reports/screenshots/ y lo embebe en el HTML)
  │     └── API: conftest crea PostsClient -> test hace GET/POST/PUT/DELETE -> conftest cierra Session
  │
  └─ 5. Escribe reports/reporte.html y reports/logs/ejecucion.log
```

**Idea central de diseño:** cada carpeta tiene una sola responsabilidad.

- `config/` → **dónde y cómo** correr (URLs, timeouts, headless).
- `data/` → **con qué datos** probar.
- `pages/` y `api/` → **cómo interactuar** con la app (Selenium / Requests).
- `tests/` → **qué validar** (solo pasos de negocio y `assert`).
- `utils/` → **herramientas de soporte** (leer archivos, loguear, sacar capturas).
- `conftest.py` → **ciclo de vida** (abrir/cerrar recursos y reaccionar a fallos).

---

## 2. Recorrido guiado del código (en orden de lectura)

Leé los archivos en este orden; cada bloque se apoya en el anterior.

### Bloque 1 · Configuración y entorno

| Archivo                                                                                    | Qué mirar y entender                                                                                                                                                                                                                                              |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [requirements.txt](proyecto-final-automation-testing-pablo-lospennato/requirements.txt)     | Qué rol cumple cada librería: `pytest` (motor), `pytest-html` (reporte), `pytest-check` (múltiples asserts), `selenium` (UI), `requests` (API). Por qué no hace falta `webdriver-manager` en Selenium 4 (Selenium Manager baja ChromeDriver solo). |
| [pytest.ini](proyecto-final-automation-testing-pablo-lospennato/pytest.ini)                 | `pythonpath = .`, `addopts` (`--self-contained-html` mete CSS e imágenes dentro de un solo archivo), `markers` (para correr `pytest -m ui` o `pytest -m api`) y configuración de `log_file`.                                                       |
| [config/settings.py](proyecto-final-automation-testing-pablo-lospennato/config/settings.py) | Uso de `Path(__file__).resolve().parents[1]` (rutas absolutas que funcionan en macOS, Windows y Linux) y `os.getenv("HEADLESS", "false")` (cómo una variable de entorno cambia el comportamiento en CI sin tocar el código).                                 |

---

### Bloque 2 · Ciclo de vida, Fixtures y Hooks

| Archivo                                                                      | Qué mirar y entender                                    |
| ---------------------------------------------------------------------------- | -------------------------------------------------------- |
| [conftest.py](proyecto-final-automation-testing-pablo-lospennato/conftest.py) | **Es el corazón del framework.** Revisá 4 cosas: |

1. **`_opciones_chrome()`**:
   - `--incognito` y `prefs` desactivan el gestor de contraseñas y el aviso de *"contraseña filtrada"* de Chrome (en SauceDemo aparece ese popup y traba los clicks).
   - `if HEADLESS:` agrega `--headless=new`, `--no-sandbox` y `--disable-dev-shm-usage` (necesarios para correr Chrome en Ubuntu dentro de GitHub Actions).
2. **Fixture `driver` con `yield`**:
   - Todo lo que está **antes** del `yield` es el **setup** (abre Chrome).
   - El `yield navegador` le entrega el navegador al test.
   - Todo lo que está **después** del `yield` es el **teardown** (`navegador.quit()`), y se ejecuta **siempre**, aunque el test falle. Como el scope por defecto es `function`, cada test abre un navegador limpio → **tests independientes**.
3. **Fixture encadenado `usuario_logueado(driver)`**:
   - Un fixture puede pedir otro fixture. Recibe `driver`, hace login y devuelve el navegador ya parado en el inventario. Evita repetir el login en los tests de inventario, carrito y checkout.
4. **Hook `pytest_runtest_makereport(item, call)`**:
   - Pytest lo llama en 3 fases por test: `setup`, `call` (la ejecución del test) y `teardown`.
   - `if reporte.when != "call" or not reporte.failed: return` filtra solo los fallos reales del test.
   - `item.funcargs.get("driver")` chequea si el test usa Selenium (si es un test de API devuelve `None` y sale).
   - Llama a `tomar_screenshot(...)` y adjunta el PNG en base64 a `reporte.extras` para que quede embebido en el HTML.

---

### Bloque 3 · Page Object Model (UI)

| Archivo                                                                                                              | Qué mirar y entender                                                                                                                                                                                                                                                                                                 |
| -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [pages/base_page.py](proyecto-final-automation-testing-pablo-lospennato/pages/base_page.py)                           | **Clase padre.** Centraliza `WebDriverWait` + `expected_conditions` (`EC`): `visibility_of_element_located`, `element_to_be_clickable`, `presence_of_all_elements_located`, `url_contains`. Fijate en `esta_visible()`: atrapa `TimeoutException` para devolver `False` sin romper el test. |
| [pages/login_page.py](proyecto-final-automation-testing-pablo-lospennato/pages/login_page.py)                         | Hereda de `BasePage`. Los localizadores son constantes de clase en `MAYÚSCULAS` como tuplas `(By.ID, "user-name")`. `abrir_pagina()` devuelve `self` para permitir encadenamiento (`LoginPage(driver).abrir_pagina().hacer_login(...)`).                                                                 |
| [pages/inventory_page.py](proyecto-final-automation-testing-pablo-lospennato/pages/inventory_page.py)                 | Uso de `Select` de Selenium para el dropdown de ordenamiento (`az`, `za`, `lohi`, `hilo`). List comprehensions para extraer textos y convertir precios (`"$29.99"` → `29.99`). Localizadores relativos dentro del primer producto.                                                                     |
| [pages/cart_page.py](proyecto-final-automation-testing-pablo-lospennato/pages/cart_page.py)                           | Manejo seguro cuando el carrito está vacío (`obtener_nombres_productos()` devuelve `[]` en vez de fallar por timeout).                                                                                                                                                                                          |
| [pages/checkout_page.py](proyecto-final-automation-testing-pablo-lospennato/pages/checkout_page.py)                   | Formulario paso 1 + lectura del mensaje de error (`[data-test='error']`) para escenarios negativos.                                                                                                                                                                                                                 |
| [pages/checkout_overview_page.py](proyecto-final-automation-testing-pablo-lospennato/pages/checkout_overview_page.py) | Paso 2 (resumen y total) + pantalla de confirmación (`"Thank you for your order!"`).                                                                                                                                                                                                                               |

**Regla de oro del POM a verificar:** abrí cualquier archivo de `tests/ui/` y comprobá que **no hay ningún `By.ID`, `By.CSS_SELECTOR` ni `find_element`**. Si mañana cambia un selector en SauceDemo, solo tocás una línea en `pages/`.

---

### Bloque 4 · Datos externos, parametrización y tests de UI

| Archivo                                                                                                    | Qué mirar y entender                                                                                                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [data/usuarios_login.csv](proyecto-final-automation-testing-pablo-lospennato/data/usuarios_login.csv)       | 2 casos positivos (`standard_user`, `performance_glitch_user`) y 4 negativos (inválido, bloqueado, usuario vacío, password vacía) en un mismo CSV, separados por la columna `resultado`.                                        |
| [data/datos_checkout.json](proyecto-final-automation-testing-pablo-lospennato/data/datos_checkout.json)     | Objeto JSON con dos listas: `validos` y `invalidos`.                                                                                                                                                                                 |
| [utils/data_loader.py](proyecto-final-automation-testing-pablo-lospennato/utils/data_loader.py)             | `csv.DictReader` (acceso por nombre de columna en vez de índice), `json.load` y `pytest.param(..., id=...)` para que en el reporte aparezcan nombres legibles (`test_login_fallido[locked_out_user]`) en vez de strings largos. |
| [tests/ui/test_login.py](proyecto-final-automation-testing-pablo-lospennato/tests/ui/test_login.py)         | `pytestmark = pytest.mark.ui` marca todo el archivo. `@pytest.mark.parametrize` corre la misma función una vez por cada fila del CSV. `@pytest.mark.negativo` permite filtrar escenarios negativos.                               |
| [tests/ui/test_inventory.py](proyecto-final-automation-testing-pablo-lospennato/tests/ui/test_inventory.py) | Verificación del catálogo y cómo validar ordenamiento comparando `precios == sorted(precios, reverse=descendente)`.                                                                                                                 |
| [tests/ui/test_cart.py](proyecto-final-automation-testing-pablo-lospennato/tests/ui/test_cart.py)           | Flujo agregar → validar botón `"Remove"` + badge `1` + presencia en carrito; y flujo remover → carrito vacío + badge `0`.                                                                                                      |
| [tests/ui/test_checkout.py](proyecto-final-automation-testing-pablo-lospennato/tests/ui/test_checkout.py)   | Helper privado `_ir_al_checkout_con_un_producto(driver)` para no repetir pasos previos. Flujo E2E completo y validación de los 3 campos obligatorios vacíos.                                                                         |

---

### Bloque 5 · Pruebas de API (Requests)

| Archivo                                                                                              | Qué mirar y entender                                                                                                                                                                                                                                                                                             |
| ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [api/posts_client.py](proyecto-final-automation-testing-pablo-lospennato/api/posts_client.py)         | Patrón **Client / Service** (el equivalente al POM para APIs). Usa `requests.Session()` para reutilizar headers y conexión. `_request()` centraliza timeout y logging (método, URL, status code, milisegundos). Diferencia entre `params=` (query string `?userId=1`) y `json=` (cuerpo JSON). |
| [data/api_posts.json](proyecto-final-automation-testing-pablo-lospennato/data/api_posts.json)         | Payloads externos para `POST` y `PUT`.                                                                                                                                                                                                                                                                        |
| [tests/api/test_posts.py](proyecto-final-automation-testing-pablo-lospennato/tests/api/test_posts.py) | Revisá 5 técnicas clave:                                                                                                                                                                                                                                                                                        |

1. **Validación de esquema (`validar_esquema`)**: no solo valida `status_code == 200`, también que cada campo exista y tenga el tipo esperado (`int`, `str`).
2. **Escenarios negativos (`404`)**: ids `0`, `101`, `99999` → status `404` y `{}`.
3. **`pytest-check` en `test_crear_post`**: a diferencia de `assert` (que corta el test en la primera línea que falla), `check.equal(...)` evalúa todas las condiciones y reporta **todas** las diferencias juntas.
4. **CRUD completo**: `GET`, `POST` (`201`), `PUT` (`200`), `DELETE` (`200`).
5. **Encadenamiento**:
   - `test_flujo_usuario_posts_comentarios`: `GET /users/1` → usa `usuario["id"]` en `GET /posts?userId=...` → usa `posts[0]["id"]` en `GET /posts/.../comments`.
   - `test_flujo_crear_y_verificar_post`: `POST` devuelve `id: 101`, se reutiliza el payload en `PUT /posts/1` y se documenta/valida explícitamente que `GET /posts/101` da `404` porque JSONPlaceholder no persiste escritura.

---

### Bloque 6 · Observabilidad y CI/CD

| Archivo                                                                                                      | Qué mirar y entender                                                                                                                                                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [utils/logger.py](proyecto-final-automation-testing-pablo-lospennato/utils/logger.py)                         | Wrapper mínimo sobre `logging.getLogger(nombre)`. Toda la configuración vive en `pytest.ini`, por eso los logs salen a la vez en `ejecucion.log` y dentro de cada test en el HTML.                                                                                                            |
| [utils/screenshot.py](proyecto-final-automation-testing-pablo-lospennato/utils/screenshot.py)                 | Sanitización del nombre del test con regex (`re.sub(r"[^\w\-]+", "_", ...)`) porque los nombres parametrizados tienen corchetes `[...]` y caracteres que pueden dar problemas en rutas de archivos. Timestamp `YYYYMMDD_HHMMSS`.                                                               |
| [.github/workflows/tests.yml](proyecto-final-automation-testing-pablo-lospennato/.github/workflows/tests.yml) | Anatomía YAML: `on` (triggers: `push`, `pull_request`, `workflow_dispatch`), `jobs.tests.runs-on: ubuntu-latest`, `env.HEADLESS: "true"`, `steps` (`checkout@v6`, `setup-python@v7` con `cache: pip`, `pip install`, `pytest`, `upload-artifact@v6` con `if: always()`). |

---

## 3. Plan de estudio práctico (4 sesiones de 30–40 min)

La mejor forma de fijar el código es **tocarlo, romperlo a propósito y volverlo atrás** (sin commitear las pruebas sucias).

### Sesión 1 · Arquitectura, Pytest y Fixtures (30 min)

- [ ] Leer `pytest.ini`, `config/settings.py` y `conftest.py`.
- [ ] Correr filtros por consola y observar qué ejecuta cada uno:
  ```bash
  pytest -m api
  pytest -m negativo
  pytest -k compra_completa
  ```
- [ ] Abrir `reports/logs/ejecucion.log` y seguir el rastro de un test desde `=== Iniciando test ===` hasta `=== Navegador cerrado ===`.

### Sesión 2 · POM, Esperas y Datos Externos (40 min)

- [ ] Leer `pages/base_page.py`, `login_page.py` y `tests/ui/test_login.py`.
- [ ] **Ejercicio 1 (datos externos):** agregá una fila nueva en `data/usuarios_login.csv` (por ejemplo, `problem_user,secret_sauce,exitoso,Products`), corré `pytest tests/ui/test_login.py` y verificá que aparece automáticamente un caso nuevo sin tocar Python. Después deshacelo con `git checkout -- data/usuarios_login.csv`.
- [ ] **Ejercicio 2 (screenshot al fallar):** cambiá temporalmente `"Products"` por `"Otra cosa"` en `test_inventory.py`, corré `pytest tests/ui/test_inventory.py -k catalogo`, abrí `reports/reporte.html` y `reports/screenshots/` para ver el fallo real y la captura embebida. Revertí con `git checkout -- tests/ui/test_inventory.py`.

### Sesión 3 · API Testing y Requests (30 min)

- [ ] Leer `api/posts_client.py` y `tests/api/test_posts.py`.
- [ ] **Ejercicio 3 (pytest-check vs assert):** en `test_crear_post`, cambiá dos `check.equal` para que fallen a la vez y corré `pytest tests/api/test_posts.py -k crear_post`. Observá que reporta ambos fallos juntos. Revertí con `git checkout -- tests/api/test_posts.py`.
- [ ] Revisar los 2 tests encadenados y trazar en papel qué dato pasa de una petición a la siguiente.

### Sesión 4 · GitHub Actions y Defensa Oral (30 min)

- [ ] Leer `.github/workflows/tests.yml` línea por línea.
- [ ] Entrar a **Actions** en GitHub → abrir la última ejecución → expandir cada step → descargar el artefacto `reportes-N.zip` y abrir el `reporte.html` descargado.
- [ ] Practicar en voz alta las preguntas de la sección 4.

---

## 4. Preguntas frecuentes de defensa o entrevista

Respuestas cortas y concretas basadas en tu proyecto:

| Pregunta                                                                                     | Respuesta clave                                                                                                                                                                                                                                                                                                                                          |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **¿Por qué usaste Page Object Model?**                                               | Para separar *cómo* se interactúa con la UI (selectores y acciones en `pages/`) de *qué* se valida (`tests/`). Si cambia un ID o un botón en la web, se corrige en un solo lugar y todos los tests siguen funcionando.                                                                                                                       |
| **¿Para qué sirve `BasePage`?**                                                    | Evita repetir código de Selenium (`WebDriverWait`, clicks, `send_keys`, logging) en cada página. Todas las páginas heredan de `BasePage`.                                                                                                                                                                                                       |
| **¿Por qué esperas explícitas (`WebDriverWait`) y no `time.sleep`?**            | `time.sleep` frena siempre el tiempo fijo aunque el elemento ya esté listo (tests lentos) o se queda corto si la red tarda (tests inestables). `WebDriverWait` espera **hasta** que se cumpla una condición concreta (`clickable`, `visible`, `url_contains`) y sigue apenas ocurre.                                                   |
| **¿Cómo garantizás que los tests sean independientes?**                             | El fixture `driver` tiene scope `function`: abre un Chrome nuevo antes de cada test y lo cierra después del `yield`, pase o falle. Ningún test depende del estado que dejó el anterior.                                                                                                                                                         |
| **¿Cómo funcionan los screenshots automáticos al fallar?**                          | Con el hook `pytest_runtest_makereport` en `conftest.py`. Intercepta el resultado de cada test; si falló en la fase `call` y usó el fixture `driver`, guarda un PNG con nombre del test + timestamp y lo inyecta en `reporte.extras` en base64 para que quede dentro del HTML.                                                               |
| **¿Qué diferencia hay entre `assert` y `pytest-check`?**                         | `assert` detiene el test en el primer fallo. `pytest-check` evalúa todas las validaciones del bloque y muestra todos los fallos juntos al final (útil al validar varios campos de un JSON).                                                                                                                                                        |
| **¿Por qué el encadenamiento de API no hace `POST` y luego `GET` del mismo id?** | Porque JSONPlaceholder es una API simulada que responde `201` con `id: 101` pero no guarda en base de datos. Hice dos flujos encadenados: uno real sobre recursos existentes (`GET /users/1` → sus posts → comentarios del primer post) y otro que reutiliza el payload del `POST` en un `PUT` y valida el `404` esperado del `id: 101`. |
| **¿Cómo corre Selenium en GitHub Actions si Linux no tiene monitor?**                | `config/settings.py` lee la variable de entorno `HEADLESS`. En local vale `false` (ves el navegador); en `tests.yml` se setea `HEADLESS: "true"`, lo que activa `--headless=new` en `ChromeOptions`.                                                                                                                                       |
| **¿Por qué `if: always()` en el paso de subir artefactos?**                        | Porque por defecto, si `pytest` falla, GitHub Actions cancela los pasos siguientes. Con `if: always()`, el reporte HTML, el log y los screenshots del fallo se suben igual, que es justo cuando más se necesitan.                                                                                                                                   |
| **¿Qué harías diferente o agregarías en una siguiente iteración?**                | Ejecución en paralelo con `pytest-xdist` para bajar los ~40 s, pruebas cross-browser (Chrome + Firefox) con una `matrix` en GitHub Actions, y validación de esquemas JSON con `jsonschema` o `pydantic`.                                                                                                                                       |

---

## 5. Checklist de dominio propio

Cuando puedas responder **sí** a estos 6 puntos sin mirar apuntes, dominás el proyecto completo:

- [ ] Puedo explicar el recorrido de un test UI desde `pytest` hasta `reporte.html`.
- [ ] Sé dónde agregar un nuevo caso de login o checkout sin escribir código Python.
- [ ] Sé explicar qué hace `yield` en `conftest.py` y cómo dispara el screenshot el hook.
- [ ] Sé explicar qué hace `PostsClient` y por qué `Session` + `_request` son mejor que llamar `requests.get()` suelto en cada test.
- [ ] Sé leer un fallo combinando `reporte.html`, `ejecucion.log` y `reports/screenshots/`.
- [ ] Sé disparar el workflow manual en GitHub Actions y descargar el artefacto con el reporte.
