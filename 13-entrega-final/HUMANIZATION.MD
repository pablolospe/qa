# Humanización del Proyecto

Registro de los cambios aplicados sobre `proyecto-final-automation-testing-pablo-lospennato/` para acercar el estilo del código al visto en clase (`brayannfarfan-alt/Prelab30-09qa`) sin perder calidad técnica ni romper pruebas.

---

## Qué se mantuvo intacto (calidad técnica)

- **Page Object Model (`pages/`)** con `BasePage` y esperas explícitas (`WebDriverWait` + `expected_conditions`).
- **Tests independientes**: cada test abre y cierra su propio Chrome (`driver` por función en `conftest.py`).
- **Datos externos parametrizados**: `usuarios_login.csv`, `datos_checkout.json` y `api_posts.json`.
- **Reportes y trazabilidad**: `pytest-html` autocontenido, logs en `reports/logs/ejecucion.log` y screenshots automáticos embebidos al fallar un test de UI.
- **Integración continua**: workflow de GitHub Actions en `.github/workflows/tests.yml`.
- **Cobertura completa**: los 33 casos de prueba (UI + API + negativos + flujos encadenados).

---

## Cambios realizados

### 1. Eliminación de type hints estrictos
- **Antes:** anotaciones de tipo en todos los métodos y firmas (`driver: WebDriver`, `-> "LoginPage"`, `-> list[WebElement]`, `-> tuple[str, str]`, `-> None`, `-> Path`, `-> requests.Response`) e imports exclusivos para tipado (`WebDriver`, `WebElement`).
- **Después:** firmas estándar de Python sin type hints, alineadas con el estilo del curso.
- **Archivos afectados:** `pages/*.py`, `api/posts_client.py`, `utils/*.py`, `conftest.py`, `tests/ui/test_checkout.py`, `tests/api/test_posts.py`.

### 2. Eliminación de encadenamiento fluido (*fluent interface*)
- **Antes:** `LoginPage.abrir_pagina()` devolvía `self` para encadenar llamadas en una línea (`LoginPage(driver).abrir_pagina().hacer_login(...)`).
- **Después:** `abrir_pagina()` no devuelve nada y los tests llaman a cada paso en líneas separadas (`login = LoginPage(driver)` / `login.abrir_pagina()` / `login.hacer_login(...)`).
- **Archivos afectados:** `pages/login_page.py`, `conftest.py`, `tests/ui/test_login.py`.

### 3. Simplificación de `api/posts_client.py`
- **Antes:** usaba `requests.Session()`, un método genérico `_request(self, metodo, ruta, **kwargs)`, medición de latencia con `elapsed.total_seconds() * 1000` y método `cerrar()` con `yield` en el fixture `posts_client`.
- **Después:** llamadas directas con `requests.get`, `requests.post`, `requests.put` y `requests.delete` (manteniendo `timeout=TIMEOUT_API` y logging de método/URL/status). En `conftest.py`, el fixture `posts_client` simplemente devuelve `PostsClient()`.
- **Archivos afectados:** `api/posts_client.py`, `conftest.py`.

### 4. Reemplazo de `pytestmark` global por decoradores explícitos
- **Antes:** `pytestmark = pytest.mark.ui` / `pytestmark = pytest.mark.api` a nivel de módulo.
- **Después:** decoradores `@pytest.mark.ui` y `@pytest.mark.api` directamente sobre cada función de test (más explícito y habitual en nivel inicial).
- **Archivos afectados:** `tests/ui/test_login.py`, `tests/ui/test_inventory.py`, `tests/ui/test_cart.py`, `tests/ui/test_checkout.py`, `tests/api/test_posts.py`.

### 5. Simplificación de expresiones "demasiado compactas"
- **`utils/data_loader.py`:** se reemplazó la comprensión de listas con ternarios anidados en `usuarios_login()` por un bucle `for` claro y directo.
- **`tests/api/test_posts.py`:**
  - `{"id", "name", "email"} <= usuario.keys()` -> `assert "id" in usuario`, `assert "name" in usuario`, `assert "email" in usuario`.
  - `{**creado, "id": 1, ...}` -> `creado.copy()` con asignaciones explícitas.
  - `assert all(...)` -> bucles `for` con `assert` directo.

### 6. Limpieza de comentarios, banners y docstrings
- Se eliminaron los banners uniformes (`# ========`, `# --------`) y los docstrings largos tipo ensayo al inicio de cada archivo.
- Se mantuvieron comentarios breves solo donde aportan contexto real (por ejemplo, valores del filtro de ordenamiento, popup de Chrome en SauceDemo o no persistencia de JSONPlaceholder).

### 7. Ajuste del `README.md`
- Se redujo el tono de documentación corporativa (badge de CI, tablas extensas, árbol con comentarios alineados, sección de "Separación de responsabilidades" y guía de extensión).
- Se conservó toda la información necesaria para la entrega: propósito, tecnologías, estructura, instalación, comandos de ejecución, casos cubiertos y explicación de reportes/logs/screenshots.
