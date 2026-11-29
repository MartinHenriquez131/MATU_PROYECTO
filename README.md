# MATU · Sistema de continuidad del cuidado

Repositorio de desarrollo de MATU · Proyecto de Capstone · Ingeniería en Informática · Duoc UC · segundo semestre 2026

MATU ayuda a que el cuidado de una persona mayor con dependencia no recaiga en una sola persona. Tiene tres capas, y el orden importa:

1. **Ficha de relevo:** su día, si se altera y a quién llamar. Se comparte con quien reemplaza a la cuidadora mediante un enlace con PIN, que vence y se puede cortar.
2. **Consumo y predicción:** la familia anota cuánto usa de cada insumo, y MATU avisa antes de que se acabe y arma la lista para reponer.
3. **Despacho:** pedido a comercios con precio exacto y un solo cobro en Webpay. Se puede apagar sin que las capas 1 y 2 dejen de funcionar.

MATU es una app móvil. En el semestre corre como aplicación web mobile first, que se abre desde el navegador del teléfono sin instalar nada (ADR-026).

**La documentación está en el repositorio [MATU](https://github.com/MartinHenriquez131/MATU):** arquitectura, modelo de datos, estrategia de pruebas, decisiones (ADR), backlog, lenguaje de la interfaz, documentos legales y los informes de revisión de cada cambio (`TESTER/`). Ese repositorio reúne además las evidencias de cada fase del curso. Este contiene el código.

## Probar MATU en línea

| Entorno | Enlace | Para qué |
|---|---|---|
| **Demostración** | **https://matu-api-demo.up.railway.app** | La app lista para recorrer, con dos familias, un catálogo y dos comercios ficticios |
| Staging | https://matu-api-production.up.railway.app | Las pruebas del equipo antes de cada cambio |

Los dos corren en Railway, **solo con datos sintéticos**. Ninguna persona real: correos de dominios reservados (`example.com` y `example.org`) y celulares de la serie `+56 9 0000 00xx`. Toda pantalla lleva el distintivo «Piloto académico con datos de prueba».

**Cuentas de la demostración.** La contraseña de las cuentas la entrega el equipo y no está en el repositorio.

| Familia o comercio | Cuenta | Rol |
|---|---|---|
| Familia Soto | Carmen Fuentes · `carmen@example.com` | administra el grupo y cuida a su mamá, María |
| Familia Soto | Luisa Contreras · `luisa@example.org` | cuidadora que la reemplaza |
| Familia Soto | Rodrigo Soto · `rodrigo@example.com` | hijo que paga los pedidos |
| Familia Soto | Javiera Soto · `javiera@example.org` | nieta, observa |
| Familia Riquelme | Patricia Riquelme · `patricia@example.com` | administra el grupo |
| Familia Riquelme | Tomás Riquelme · `tomas@example.org` | observa |
| Almacén El Ejemplo | `comercio@example.com` | prepara su parte de los pedidos |
| Bodega La Muestra | `comercio2@example.com` | prepara su parte de los pedidos |

- **La página del relevo** se abre con el enlace que genera «Compartir con un relevo» (`/r#…`) y el PIN de cuatro números que se ve una sola vez. Quien recibe el enlace no necesita cuenta.
- **Los pagos** van por Webpay Plus en el ambiente de integración de Transbank, con sus tarjetas de prueba. No se cobra dinero real, y MATU nunca ve los datos de la tarjeta.
- **La demostración se restablece** en unos 2 segundos antes de cada presentación. El procedimiento está en `docs/entorno-demo.md` del repositorio MATU.

## Estado al cierre del semestre

| Parte | Estado |
|---|---|
| API (`backend/app/`) | FastAPI, en un monolito modular de diez módulos (`iam`, `care_circle`, `care_plan`, `consumption`, `catalog`, `ordering`, `payments`, `fulfillment`, `notifications` y `backoffice`), cada uno con `domain/`, `application/`, `infrastructure/` y `api/`. Errores RFC 7807 y logs JSON con `request_id`, sin cuerpos de petición, texto de la ficha, tokens ni PIN |
| Aplicación web (`web/`) | React 19 y TypeScript con Vite y Tailwind CSS v4. Trae la app de la familia, la página del relevo, la vista del comercio y la consola de operación. La API la sirve desde el mismo origen, sin CORS |
| Datos | PostgreSQL 16 con Row Level Security forzado en cada tabla de negocio: un recurso de otra familia responde 404, nunca 403. La ficha se cifra por sección con AES-256-GCM y una clave por persona. 36 migraciones de Alembic, todas reversibles (`0001` a `0036`) |
| Trabajos programados | `python -m app.tareas`: borrados por plazo de conservación, aviso de lo que se acaba, publicador de avisos, conciliación de pagos y despacho. Cada uno corre con el rol de base de datos que le corresponde. En Railway, como servicios de cron |
| Pruebas | 2476 funciones de prueba del backend en 203 archivos, entre ellas las de aislamiento contra PostgreSQL real, las de arquitectura y los seis recorridos críticos de punta a punta (`backend/tests/e2e/`). Además, 105 archivos de pruebas de interfaz en `web/pruebas/` |
| Carga | Script de k6 en `infra/carga/`. La meta del piloto (10 usuarios, 0 % de fallos y mediana bajo 800 ms por paso) se cumple sobre una base recién preparada. El pago se encarece con el volumen: es una limitación conocida, documentada en la arquitectura (RNF-05) |
| Integración continua | GitHub Actions en cada push y en cada pull request. En verde |

Lo que no se construye en el semestre, aunque el modelo de datos tenga sus tablas: el pago dividido entre familiares, la reposición programada, la app de repartidor y la liquidación automática. La conciliación con la boleta del comercio (RF-31) queda pendiente, porque con comercios ficticios no hay boletas que conciliar.

## Estructura

```
MATU_PROYECTO/
├── README.md
├── CLAUDE.md                      instrucciones para el desarrollo asistido por IA
├── .env.example                   plantilla de variables locales (copiar a .env)
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md   checklist de la definición de terminado
│   └── workflows/ci.yml           integración continua
├── backend/
│   ├── pyproject.toml             dependencias y configuración de ruff, mypy y pytest
│   ├── app/
│   │   ├── main.py                crea la app y monta los routers de cada módulo
│   │   ├── servidor.py            arranque detrás del proxy de Railway
│   │   ├── tareas.py              trabajos programados (python -m app.tareas)
│   │   ├── core/                  configuración, seguridad, sesión por grupo, errores y logs
│   │   ├── shared/                auditoría, outbox, reloj y puertos comunes
│   │   └── modules/               los diez módulos de negocio
│   ├── alembic/versions/          migraciones 0001 a 0036
│   ├── db/                        modelo de datos en SQL y generadores de diagramas
│   └── tests/                     pruebas de dominio, integración, aislamiento, arquitectura y e2e
├── web/                           aplicación web mobile first (ver web/README.md)
├── docs/                          contrato OpenAPI (docs/api/) y especificaciones de diseño (docs/diseno/)
├── infra/
│   ├── docker-compose.yml         PostgreSQL 16 y Redis 7 para el entorno local
│   ├── postgres/init/             crea los roles, la base y btree_gist al primer arranque
│   ├── railway/                   imagen, despliegue y verificación en Railway
│   ├── semillas/                  datos sintéticos de la demostración
│   └── carga/                     prueba de carga con k6
├── Demo/                          demo navegable de la presentación de la Fase 2 (30 de octubre)
└── spikes/                        pruebas de concepto de Transbank, fuera del producto
```

## Tecnologías

| Área | Tecnología |
|---|---|
| Backend | Python 3.12, FastAPI sobre Uvicorn, Pydantic v2 con `pydantic-settings` |
| Base de datos | PostgreSQL 16 con Row Level Security forzado, y Redis 7 |
| Acceso a datos | SQLAlchemy 2 con psycopg 3, y Alembic para las migraciones |
| Aplicación web | React 19, TypeScript, Vite, Tailwind CSS v4, `lucide-react` y Axios |
| Pagos | Transbank Webpay Plus en venta normal: un solo cobro del total confirmado (ADR-027) |
| Despliegue | Docker y Railway, con servicios de cron para los trabajos programados |
| Calidad | GitHub Actions, ruff, mypy, detect-secrets, pip-audit, pytest, eslint, Vitest y k6 |

## Ejecutar MATU sin Railway

Requiere Docker, Python 3.12 y Node 22.12 o más nuevo. Los comandos son para Git Bash, desde la raíz del repositorio. En macOS o Linux funcionan igual, salvo donde se indica.

**1. Variables de entorno.** Copia la plantilla:

```
cp .env.example .env
```

Cada variable de `.env.example` explica qué hace y cómo generarla. Lo mínimo para usar la app completa en local:

- **Las contraseñas de la base.** La de `MIGRATIONS_DATABASE_URL` coincide con `MATU_OWNER_PASSWORD`, la de `DATABASE_URL` con `MATU_APP_PASSWORD` y la de `MATU_TEST_DSN` con `POSTGRES_PASSWORD`. Usa solo letras, números y guiones.
- **Los secretos.** `PEPPER_EMAIL`, `JWT_CLAVE`, `PEPPER_PIN`, `PEPPER_LIMITES`, `PEPPER_RECUPERACION` y `CODIGO_RETIRO_SECRETO`, cada uno distinto y generado con el comando de su comentario.
- **La ficha cifrada.** `CUSTODIA_KEK=entorno_sintetico` y una `KEK_ENTORNO` generada. Sin ellas, la ficha responde 503.
- **El despacho.** `CAPA3_HABILITADA=true` y `PASARELA_PAGO=falsa`, que aprueba el pago sin conectarse a Transbank. Con `integracion`, el pago va a Webpay de pruebas.

Nunca subas el `.env`: está en `.gitignore`.

**2. Base de datos y Redis.** La primera vez que se crea el volumen, `infra/postgres/init/10_matu.sh` crea los roles, la base `matu` y la extensión `btree_gist`:

```
docker compose --env-file .env -f infra/docker-compose.yml up -d --wait
```

Si ya tienes un PostgreSQL usando el puerto 5432, detenlo antes.

**3. Backend: dependencias y migraciones.**

```
cd backend
python -m venv .venv
source .venv/Scripts/activate
pip install -e ".[dev]"
alembic upgrade head
cd ..
```

En macOS o Linux, el entorno se activa con `source .venv/bin/activate`. En Windows, si `python` no es la versión 3.12, crea el entorno con `py -3.12 -m venv .venv`.

**4. Aplicación web.** La API sirve el build de `web/dist`:

```
cd web
npm ci
npm run build
cd ..
```

**5. Datos de la demostración.** Siembra las dos familias, el catálogo y los comercios. Corre desde la raíz, con el entorno virtual de `backend/` activo:

```
python infra/semillas/demo.py
```

La contraseña de las cuentas es la de `SEMILLA_CONTRASENA`. Si no la defines, la semilla genera una y la deja en `infra/semillas/salida/contrasena-demo.txt`, que git ignora. Los detalles y las opciones (`--restablecer`, `--mostrar-credenciales`) están en `infra/semillas/README.md`.

**6. Levantar MATU.**

```
cd backend
uvicorn app.main:app --reload
```

- **La app** queda en `http://localhost:8000`, con las mismas cuentas de la tabla de arriba.
- **`/v1/salud`** responde `{"estado": "ok"}`.
- **La documentación interactiva de la API** está en `http://localhost:8000/docs`. Solo se publica con `ENTORNO=local` o `pruebas`.
- **El enlace del relevo** se arma con `ORIGEN_WEB`, que tiene que ser `https`. En local, cambia el origen por `http://localhost:8000` al abrirlo.

**Para desarrollar la interfaz** con recarga en caliente, deja la API corriendo y, en otra terminal, levanta la web con `npm run dev:api`. Queda en `http://localhost:5173`, y lleva `/v1` a la API por proxy. Con `npm run dev`, sin API, la web usa un doble del contrato (`web/README.md`).

**Trabajos programados.** Desde `backend/`: `python -m app.tareas <nombre>`, por ejemplo `quiebres` o `avisos`, o `todas_diarias`. Necesitan `SCHEDULER_DATABASE_URL` y `PUBLISHER_DATABASE_URL`, con los roles `matu_scheduler` y `matu_publisher`.

**Volver a empezar.** Para dejar la base vacía, borra el volumen con `docker compose --env-file .env -f infra/docker-compose.yml down -v` y repite desde el paso 2. Para rehacer solo el esquema, usa `alembic downgrade base` y `alembic upgrade head`.

## Pruebas

Desde la raíz del repositorio:

```
(cd backend && pytest -q)        # backend, contra el PostgreSQL local
(cd web && npm test)             # interfaz, con Vitest
```

- **Las pruebas del backend borran los datos de la base local** antes de sembrar los suyos. No guardes datos de trabajo en ella: después de correrlas, vuelve a sembrar con el paso 5.
- **La carga con k6** se corre contra la API local, nunca contra Railway ni Transbank. Las instrucciones están en `infra/carga/README.md`.
- **Una migración nueva** se crea con `alembic revision --rev-id 0037 -m "descripción"`, para mantener la numeración correlativa. Tiene que bajar y subir limpia.

## Integración continua

`.github/workflows/ci.yml` corre en cada push y en cada pull request, con tres trabajos:

1. **`ci`**, contra un PostgreSQL 16 desechable:
   - estilo y formato (ruff);
   - tipos (mypy);
   - secretos (detect-secrets) y dependencias con vulnerabilidades conocidas (pip-audit);
   - el contrato `openapi.json` al día;
   - migraciones de subida, bajada y subida;
   - pytest con cobertura por capa;
   - la trazabilidad: cada requisito obligatorio con su prueba.
2. **`web`:** eslint, tipos, pruebas de interfaz con Vitest, el build de Vite y los contratos de la app al día.
3. **`imagen`:** construye la imagen de Docker que se despliega en Railway.

## Despliegue en Railway

La imagen (`infra/railway/Dockerfile`) compila la web y la sirve junto con la API. Se despliega con un solo comando, desde la raíz del repositorio:

```
railway up --service matu-api --ci
```

Antes del primer despliegue hay que crear los servicios, cargar los secretos y preparar la base. Todo eso, junto con las variables, los cron y la verificación del proxy, está en [infra/railway/README.md](infra/railway/README.md). El entorno de demostración es un proyecto aparte, con su propia base y sus propios secretos (`docs/entorno-demo.md` del repositorio MATU).

## Forma de trabajo

- **Scrum, en sprints de una semana,** de viernes a jueves. El tablero está en Trello y el calendario en `docs/sprints/` del repositorio MATU.
- **Roles (ADR-030):**
  - Jorge Espinoza es Product Owner y desarrolla;
  - Martín Henríquez es Scrum Master: despliega, prueba en el teléfono, hace la usabilidad y revisa y fusiona cada pull request, con su informe en `TESTER/` del repositorio MATU. Nadie fusiona su propio trabajo.
- **Cada historia va en su propia rama** (`matu-63-vista-comercio`) y entra a `main` por pull request, con el pipeline en verde. La plantilla trae el checklist de la definición de terminado.
- **El desarrollo es asistido por IA,** con Claude Code y agentes especializados (`CLAUDE.md`). El código generado cumple la misma definición de terminado que el escrito a mano, y nunca se entregan datos reales ni secretos al asistente.

## Integrantes del equipo

* **Jorge Espinoza** · Product Owner y desarrollador
* **Martín Henríquez** · Scrum Master, despliegue y pruebas
