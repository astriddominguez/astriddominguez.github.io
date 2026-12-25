---
layout: post
title: "Arquitectura por capas en Python: domain, application, infrastructure y presentation con FastAPI"
date: 2026-12-25 00:00:00 +0000
category: "Backend y seguridad"
tags: [arquitectura, clean-architecture, ddd, fastapi, python, sqlalchemy, redis, mongodb, pydantic, buenas-practicas]
published: true
---

Al principio, una API cabe en un solo archivo: un `main.py` con las rutas, las consultas a la base de datos y alguna validación. Pero el proyecto crece, aparecen Redis, una segunda base de datos y reglas de negocio cada vez más complicadas, y llega el día en que cambiar una línea rompe tres cosas que no tenían nada que ver.

La **arquitectura por capas** existe para evitar ese caos. En este post te cuento cómo organizar un backend en Python en **cuatro capas** (**domain**, **application**, **infrastructure** y **presentation**), qué va en cada una, qué reglas hay que respetar y, sobre todo, verás **un ejemplo de cada pieza**: entidades, value objects, enums, reglas, casos de uso, interfaces, mappers, modelos, repositorios, cachés, servicios, dependencias, schemas, routers y documentación. Todo el ejemplo usa [FastAPI]({% post_url 2026-11-11-fastapi-django-flask %}).

## La idea en 30 segundos

Separamos el código según **la pregunta que responde**:

| Capa | Pregunta que responde | Ejemplos |
|---|---|---|
| **domain** | ¿Qué es válido en mi negocio? | Una alerta no puede reconocerse dos veces |
| **application** | ¿Qué sabe hacer el sistema? | Obtener una alerta, crear una alerta, reconocerla |
| **infrastructure** | ¿Con qué tecnología lo hago? | PostgreSQL, Redis, MongoDB |
| **presentation** | ¿Cómo se comunica con el exterior? | Endpoints HTTP, validación de JSON, documentación |

Y una regla de oro, la **regla de dependencia**: **las dependencias siempre apuntan hacia dentro**. Las capas de fuera conocen a las de dentro, pero nunca al revés.

```text
   ┌───────────────────────────────────────────────────────┐
   │  presentation   (FastAPI, Pydantic: routers, schemas) │
   │   ┌───────────────────────────────────────────────┐   │
   │   │ infrastructure (SQLAlchemy, Redis, MongoDB)   │   │
   │   │   ┌───────────────────────────────────────┐   │   │
   │   │   │ application  (casos de uso, contratos)│   │   │
   │   │   │   ┌───────────────────────────────┐   │   │   │
   │   │   │   │ domain (reglas de negocio)    │   │   │   │
   │   │   │   └───────────────────────────────┘   │   │   │
   │   │   └───────────────────────────────────────┘   │   │
   │   └───────────────────────────────────────────────┘   │
   └───────────────────────────────────────────────────────┘
              las flechas de "import" van hacia el centro
```

| Esta capa… | puede importar de… | nunca importa de… |
|---|---|---|
| domain | nadie (solo la librería estándar) | application, infrastructure, presentation |
| application | domain | infrastructure, presentation |
| infrastructure | application, domain | presentation |
| presentation | application, domain e infrastructure (solo para conectar las piezas) | — |

¿Por qué así? Porque **lo que menos cambia está en el centro**. Las reglas de negocio ("una alerta resuelta no se puede volver a abrir") duran años; la base de datos, el framework o la caché pueden cambiar mañana. Si el dominio no sabe nada de PostgreSQL, cambiar PostgreSQL no lo toca.

Esta forma de trabajar viene de ideas como la [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) de Robert C. Martin, la [arquitectura hexagonal](https://alistair.cockburn.us/hexagonal-architecture/) de Alistair Cockburn y el [Domain-Driven Design](https://martinfowler.com/bliki/DomainDrivenDesign.html). No hace falta conocerlas para seguir el post: aquí vamos a lo práctico.

## El ejemplo: una API de alertas de seguridad

Vamos a construir una API que gestiona **alertas de seguridad** (una intrusión, un malware, un phishing…). Cada alerta tiene un tipo, una severidad, un título y una **detección** (qué sensor la detectó y con cuánta confianza). Los analistas pueden **reconocer** una alerta ("la estoy mirando yo") y después **resolverla**. Además, **cada acción queda auditada**.

Las tecnologías:

- **PostgreSQL** con **SQLAlchemy** para guardar las alertas.
- **Redis** como caché, para no ir a la base de datos cada vez que alguien consulta la misma alerta.
- **MongoDB** para el registro de auditoría.
- **FastAPI** y **Pydantic** para la API HTTP.

## Estructura de carpetas

```text
app/
├── domain/                     # 1. Reglas de negocio (Python puro)
│   ├── __init__.py
│   ├── entities.py             #    Alert
│   ├── value_objects.py        #    Detection, AuditEntry
│   ├── enums.py                #    AlertType, Severity, AlertStatus, AuditAction
│   ├── exceptions.py           #    DomainError y sus hijas
│   └── rules/                  #    Una regla por archivo
│       ├── __init__.py
│       ├── base.py             #    SeverityRule (Protocol)
│       ├── critical_malware.py
│       └── low_confidence.py
├── application/                # 2. Casos de uso y contratos
│   ├── __init__.py
│   ├── use_cases.py            #    GetAlert, ListAlerts, CreateAlert, AcknowledgeAlert
│   ├── interfaces.py           #    AlertRepository, AlertCache, AuditLog
│   ├── dtos.py                 #    AlertDTO, PageDTO, CreateAlertCommand
│   ├── mappers.py              #    Entidad → DTO
│   ├── exceptions.py           #    AlertNotFoundError, AuditUnavailableError
│   └── utils.py                #    utc_now, page_to_offset
├── infrastructure/             # 3. Detalles técnicos
│   ├── __init__.py
│   ├── config.py               #    Settings (variables de entorno)
│   ├── database.py             #    Engine y sesiones de SQLAlchemy
│   ├── models/
│   │   └── alert_model.py      #    Tabla "alerts"
│   ├── repositories/
│   │   └── alert_repository.py #    SqlAlchemyAlertRepository
│   ├── caches/
│   │   └── alert_cache.py      #    RedisAlertCache
│   └── services/
│       └── audit_service.py    #    MongoAuditLog
├── presentation/               # 4. HTTP
│   ├── __init__.py
│   ├── dependencies.py         #    Quién construye qué (Depends)
│   ├── docs.py                 #    Metadatos de OpenAPI
│   ├── error_handlers.py       #    Excepciones → respuestas HTTP
│   ├── schemas/
│   │   └── alert_schemas.py    #    Pydantic: lo que entra y sale por HTTP
│   └── routers/
│       └── alert_router.py     #    Endpoints /alerts
└── main.py                     # Crea la app y conecta todo
tests/
├── domain/
├── application/
└── presentation/
```

Los ejemplos usan **Python 3.12**, **FastAPI**, **Pydantic v2** y **SQLAlchemy 2.0**. Vamos capa a capa, de dentro hacia fuera.

---

## 1. Domain: las reglas de negocio

El dominio es **el corazón** del sistema. Responde a tres preguntas:

- **¿Qué conceptos existen?** Alerta, detección, auditoría…
- **¿Qué valores son válidos?** Una confianza entre 0 y 1, un título que no esté vacío…
- **¿Qué cambios están permitidos?** Una alerta abierta se puede reconocer; una resuelta, no.

### Las 8 reglas del dominio

1. **No importa nada de otras capas.**
2. **No usa tecnología externa**: nada de SQLAlchemy, FastAPI, Pydantic, Redis ni MongoDB. Solo la [librería estándar](https://docs.python.org/3/library/index.html).
3. **No hace I/O**: no lee archivos, no llama a la red, no consulta bases de datos.
4. **No coordina pasos** ("buscar, auditar, guardar…"). Eso es trabajo de application.
5. **Las reglas viven dentro de las entidades**, no repartidas por los endpoints.
6. **Una entidad nunca existe en un estado inválido**: se valida al crearla, en `__post_init__`.
7. **Los errores son errores de dominio** (`DomainError`), no `HTTPException`.
8. **Se testea sin infraestructura**: sin base de datos, sin Docker, sin nada. Solo `pytest`.

> Un truco para saber si algo es de dominio: **¿un experto del negocio que no sabe programar entendería la regla?** "Una alerta resuelta no se puede reconocer" → dominio. "Guardar en Redis durante 5 minutos" → infraestructura.

### Enums: `enums.py`

Un **enum** es una **lista cerrada de valores posibles**. Si una alerta solo puede ser de tres tipos, no uses un `str` cualquiera: usa un enum y Python te impedirá escribir `"malwre"` por error.

```python
# app/domain/enums.py
from enum import StrEnum


class AlertType(StrEnum):
    INTRUSION = "intrusion"
    MALWARE = "malware"
    PHISHING = "phishing"


class Severity(StrEnum):
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"


class AlertStatus(StrEnum):
    OPEN = "open"
    ACKNOWLEDGED = "acknowledged"
    RESOLVED = "resolved"


class AuditAction(StrEnum):
    ALERT_CREATED = "alert.created"
    ALERT_ACKNOWLEDGED = "alert.acknowledged"
    ALERT_RESOLVED = "alert.resolved"
```

`StrEnum` (Python 3.11+) hace que cada valor sea también un `str`, así que `Severity.HIGH == "high"` es `True` y se convierte a JSON sin problemas.

📖 [enum](https://docs.python.org/3/library/enum.html) · [Enum HOWTO](https://docs.python.org/3/howto/enum.html)

### Errores de dominio: `exceptions.py`

Cada error **dice qué regla se rompió**. Todos heredan de `DomainError`, así luego podremos capturarlos de golpe en la capa de presentación.

```python
# app/domain/exceptions.py
class DomainError(Exception):
    """Base de todos los errores de dominio: se ha roto una regla de negocio."""


class InvalidDetectionError(DomainError):
    """La detección tiene datos imposibles."""


class InvalidAlertError(DomainError):
    """La alerta tiene datos imposibles."""


class InvalidAuditEntryError(DomainError):
    """La entrada de auditoría tiene datos imposibles."""


class InvalidStatusTransitionError(DomainError):
    """Se intentó un cambio de estado no permitido."""

    def __init__(self, current: str, target: str) -> None:
        super().__init__(f"Una alerta en estado '{current}' no puede pasar a '{target}'")
        self.current = current
        self.target = target
```

Si el proyecto es pequeño, también pueden ir al principio de `entities.py`; cuando crecen, mejor en su propio archivo.

📖 [Errores y excepciones (tutorial)](https://docs.python.org/3/tutorial/errors.html) · [Excepciones integradas](https://docs.python.org/3/library/exceptions.html)

### Value Objects: `value_objects.py`

Un **value object** es un objeto en el que **solo importa su valor**: no tiene identidad propia. Dos detecciones con el mismo sensor, la misma confianza y la misma fecha son **intercambiables**, igual que dos billetes de 10 €. Normalmente **no tienen ID** y **no cambian** (son inmutables).

En Python los construimos con [dataclasses](https://docs.python.org/3/library/dataclasses.html) y `frozen=True`:

```python
# app/domain/value_objects.py
from dataclasses import dataclass
from datetime import datetime
from uuid import UUID

from app.domain.enums import AuditAction
from app.domain.exceptions import InvalidAuditEntryError, InvalidDetectionError

RELIABLE_CONFIDENCE = 0.8


@dataclass(frozen=True, slots=True)
class Detection:
    source: str         # qué sensor la detectó, por ejemplo "ids-sensor-01"
    confidence: float   # de 0 a 1
    detected_at: datetime

    def __post_init__(self) -> None:
        if not self.source.strip():
            raise InvalidDetectionError("La detección necesita un origen")
        if not 0 <= self.confidence <= 1:
            raise InvalidDetectionError("La confianza debe estar entre 0 y 1")
        if self.detected_at.tzinfo is None:
            raise InvalidDetectionError("La fecha de detección debe incluir zona horaria")

    @property
    def is_reliable(self) -> bool:
        return self.confidence >= RELIABLE_CONFIDENCE


@dataclass(frozen=True, slots=True)
class AuditEntry:
    action: AuditAction
    actor: str
    alert_id: UUID
    occurred_at: datetime

    def __post_init__(self) -> None:
        if not self.actor.strip():
            raise InvalidAuditEntryError("Toda acción auditada necesita un responsable")
        if self.occurred_at.tzinfo is None:
            raise InvalidAuditEntryError("La fecha debe incluir zona horaria")
```

Fíjate en tres detalles:

- **`frozen=True`**: si intentas `detection.confidence = 2`, Python lanza `FrozenInstanceError`. Inmutable.
- **`__post_init__`**: se ejecuta justo después del `__init__` que genera la dataclass. Es el sitio para validar. Si algo no cuadra, el objeto **ni siquiera llega a existir**.
- **`dataclass` compara por valor**: `Detection("a", 0.9, t) == Detection("a", 0.9, t)` es `True`.

📖 [dataclasses](https://docs.python.org/3/library/dataclasses.html) · [PEP 557](https://peps.python.org/pep-0557/) · [Value Object, de Martin Fowler](https://martinfowler.com/bliki/ValueObject.html)

### Entities: `entities.py`

Una **entidad** tiene **identidad propia**: aunque cambien sus datos, **sigue siendo la misma cosa**. Una alerta que pasa de "abierta" a "reconocida" sigue siendo la misma alerta. Por eso normalmente tiene un **ID**.

Y aquí está la clave: **las reglas viven dentro de la entidad**. No es un saco de datos; tiene métodos que **solo permiten cambios válidos**.

```python
# app/domain/entities.py
from __future__ import annotations

from collections.abc import Iterable
from dataclasses import dataclass
from typing import TYPE_CHECKING
from uuid import UUID, uuid4

from app.domain.enums import AlertStatus, AlertType, Severity
from app.domain.exceptions import InvalidAlertError, InvalidStatusTransitionError
from app.domain.value_objects import Detection

if TYPE_CHECKING:  # solo para el editor y mypy, evita un import circular
    from app.domain.rules.base import SeverityRule

MAX_TITLE_LENGTH = 200


@dataclass(slots=True)
class Alert:
    id: UUID
    type: AlertType
    severity: Severity
    title: str
    detection: Detection
    status: AlertStatus = AlertStatus.OPEN
    acknowledged_by: str | None = None

    def __post_init__(self) -> None:
        self.title = self.title.strip()
        if not self.title:
            raise InvalidAlertError("El título no puede estar vacío")
        if len(self.title) > MAX_TITLE_LENGTH:
            raise InvalidAlertError(f"El título no puede superar {MAX_TITLE_LENGTH} caracteres")
        if self.status is AlertStatus.ACKNOWLEDGED and not self.acknowledged_by:
            raise InvalidAlertError("Una alerta reconocida debe indicar quién la reconoció")

    # --- Crear ---------------------------------------------------------
    @classmethod
    def create(
        cls, type: AlertType, severity: Severity, title: str, detection: Detection
    ) -> Alert:
        """Una alerta nueva siempre nace abierta y con un ID nuevo."""
        return cls(id=uuid4(), type=type, severity=severity, title=title, detection=detection)

    # --- Cambios permitidos -------------------------------------------
    def acknowledge(self, user: str) -> None:
        if self.status is not AlertStatus.OPEN:
            raise InvalidStatusTransitionError(self.status, AlertStatus.ACKNOWLEDGED)
        if not user.strip():
            raise InvalidAlertError("Hay que indicar quién reconoce la alerta")
        self.status = AlertStatus.ACKNOWLEDGED
        self.acknowledged_by = user

    def resolve(self) -> None:
        if self.status is AlertStatus.RESOLVED:
            raise InvalidStatusTransitionError(self.status, AlertStatus.RESOLVED)
        self.status = AlertStatus.RESOLVED

    def reclassify(self, rules: Iterable[SeverityRule]) -> None:
        """Aplica la primera regla que tenga algo que decir sobre la severidad."""
        for rule in rules:
            new_severity = rule.evaluate(self)
            if new_severity is not None:
                self.severity = new_severity
                return
```

Lo importante:

- No hay ningún `alert.status = "resolved"` suelto por el código: para cambiar el estado **hay que pasar por `acknowledge()` o `resolve()`**, que comprueban las reglas.
- `Alert.create()` es un **constructor con nombre**: deja claro que una alerta nueva siempre nace abierta.
- Generar un `uuid4()` no es I/O ni tecnología externa (es librería estándar), así que puede vivir aquí.

📖 [dataclasses](https://docs.python.org/3/library/dataclasses.html) · [classmethod](https://docs.python.org/3/library/functions.html#classmethod)

### Rules: `rules/`

Una **regla** es una **pieza de lógica con su propia interfaz**, de la que hay **varias del mismo tipo**. En nuestro caso, reglas que pueden cambiar la severidad de una alerta. Ponemos **una regla por archivo**, así añadir una nueva no obliga a tocar las demás.

Primero, la interfaz común, con [`typing.Protocol`](https://docs.python.org/3/library/typing.html#typing.Protocol):

```python
# app/domain/rules/base.py
from typing import Protocol

from app.domain.entities import Alert
from app.domain.enums import Severity


class SeverityRule(Protocol):
    """Una regla que puede decidir la severidad de una alerta."""

    def evaluate(self, alert: Alert) -> Severity | None:
        """Devuelve la nueva severidad, o None si la regla no aplica."""
        ...
```

Y dos reglas concretas:

```python
# app/domain/rules/critical_malware.py
from app.domain.entities import Alert
from app.domain.enums import AlertType, Severity


class CriticalMalwareRule:
    """Un malware detectado con alta confianza siempre es crítico."""

    def evaluate(self, alert: Alert) -> Severity | None:
        if alert.type is AlertType.MALWARE and alert.detection.is_reliable:
            return Severity.CRITICAL
        return None
```

```python
# app/domain/rules/low_confidence.py
from app.domain.entities import Alert
from app.domain.enums import Severity

LOW_CONFIDENCE_THRESHOLD = 0.3


class LowConfidenceRule:
    """Si el sensor casi no está seguro, la alerta baja a severidad baja."""

    def evaluate(self, alert: Alert) -> Severity | None:
        if alert.detection.confidence < LOW_CONFIDENCE_THRESHOLD:
            return Severity.LOW
        return None
```

¿Te has dado cuenta de que `CriticalMalwareRule` **no hereda** de `SeverityRule`? Esa es la gracia de `Protocol`: es **tipado estructural** (*duck typing* con tipos). Si una clase tiene un método `evaluate` con la firma correcta, **ya cumple** el protocolo, y mypy lo comprueba.

La alternativa clásica es una clase abstracta con [`abc`](https://docs.python.org/3/library/abc.html), donde sí hay que heredar y Python impide instanciar una clase que no implemente todos los métodos:

```python
from abc import ABC, abstractmethod


class SeverityRule(ABC):
    @abstractmethod
    def evaluate(self, alert: Alert) -> Severity | None: ...


class CriticalMalwareRule(SeverityRule):  # aquí hay que heredar
    def evaluate(self, alert: Alert) -> Severity | None: ...
```

| | `Protocol` | `ABC` |
|---|---|---|
| ¿Hay que heredar? | No | Sí |
| ¿Quién lo comprueba? | mypy / el editor | Python, al instanciar |
| Ideal para | Contratos entre capas, código desacoplado | Jerarquías donde quieres compartir código base |

📖 [typing.Protocol](https://docs.python.org/3/library/typing.html#typing.Protocol) · [Protocols en mypy](https://mypy.readthedocs.io/en/stable/protocols.html) · [PEP 544](https://peps.python.org/pep-0544/) · [abc](https://docs.python.org/3/library/abc.html)

### Testear el dominio

Sin base de datos, sin FastAPI, sin Docker. Solo Python:

```python
# tests/domain/test_alert.py
from datetime import UTC, datetime

import pytest

from app.domain.entities import Alert
from app.domain.enums import AlertStatus, AlertType, Severity
from app.domain.exceptions import InvalidDetectionError, InvalidStatusTransitionError
from app.domain.rules.critical_malware import CriticalMalwareRule
from app.domain.value_objects import Detection


def make_alert(confidence: float = 0.9, type: AlertType = AlertType.MALWARE) -> Alert:
    detection = Detection("ids-sensor-01", confidence, datetime.now(UTC))
    return Alert.create(type, Severity.MEDIUM, "Troyano en el portátil de RR. HH.", detection)


def test_una_alerta_nueva_nace_abierta() -> None:
    assert make_alert().status is AlertStatus.OPEN


def test_no_se_puede_reconocer_dos_veces() -> None:
    alert = make_alert()
    alert.acknowledge("astrid")
    with pytest.raises(InvalidStatusTransitionError):
        alert.acknowledge("otra-persona")


def test_la_confianza_no_puede_pasar_de_1() -> None:
    with pytest.raises(InvalidDetectionError):
        Detection("ids-sensor-01", 1.5, datetime.now(UTC))


def test_malware_fiable_pasa_a_critico() -> None:
    alert = make_alert(confidence=0.95)
    alert.reclassify([CriticalMalwareRule()])
    assert alert.severity is Severity.CRITICAL
```

Estos tests tardan milisegundos. Esa es una de las grandes ventajas de tener un dominio limpio.

---

## 2. Application: los casos de uso

La capa de aplicación **coordina**. No decide si una alerta se puede reconocer (eso lo sabe la entidad), pero sí sabe que, para reconocerla, hay que **buscarla, pedirle que se reconozca, guardarla, limpiar la caché y auditarlo**.

Para saber dónde va cada cosa, hazte estas preguntas:

| Pregunta | Archivo |
|---|---|
| ¿Hay que coordinar varios pasos? | `use_cases.py` |
| ¿Hace falta algo de fuera, pero sin atarse a una tecnología? | `interfaces.py` |
| ¿Cómo viajan los datos entre capas? | `dtos.py` |
| ¿Hay que pasar los datos de una forma a otra? | `mappers.py` |
| ¿Algo puede fallar en el caso de uso, no por una regla de negocio? | `exceptions.py` |
| ¿La función auxiliar la usan varios casos de uso? | `utils.py` |

### Interfaces: `interfaces.py`

Una **interfaz** es el **contrato** entre application e infrastructure: dice **qué** se puede hacer, pero **no cómo**. Es una lista de métodos con su firma y sin código dentro.

Y una idea muy importante: **la interfaz la define quien la necesita, no quien la implementa**. El caso de uso dice "necesito algo que me dé alertas por ID"; luego infraestructura decide si eso es PostgreSQL, MongoDB o un diccionario en memoria. A esto se le llama **inversión de dependencias** (la D de SOLID).

```python
# app/application/interfaces.py
from typing import Protocol
from uuid import UUID

from app.domain.entities import Alert
from app.domain.enums import AlertStatus
from app.domain.value_objects import AuditEntry


class AlertRepository(Protocol):
    """Dónde se guardan las alertas de forma permanente."""

    async def get_by_id(self, alert_id: UUID) -> Alert | None: ...

    async def find_all(
        self, *, status: AlertStatus | None, offset: int, limit: int
    ) -> tuple[list[Alert], int]:
        """Devuelve la página pedida y el total de alertas que cumplen el filtro."""
        ...

    async def save(self, alert: Alert) -> None: ...


class AlertCache(Protocol):
    """Copia rápida y temporal de las alertas."""

    async def get(self, alert_id: UUID) -> Alert | None: ...

    async def set(self, alert: Alert) -> None: ...

    async def delete(self, alert_id: UUID) -> None: ...


class AuditLog(Protocol):
    """Registro de quién hizo qué y cuándo."""

    async def record(self, entry: AuditEntry) -> None: ...
```

Fíjate en que los contratos hablan **el idioma del dominio** (`Alert`, `AuditEntry`), nunca de modelos de SQLAlchemy ni documentos de MongoDB.

📖 [Protocols en mypy](https://mypy.readthedocs.io/en/stable/protocols.html) · [Repository, de Martin Fowler](https://martinfowler.com/eaaCatalog/repository.html)

### DTOs: `dtos.py`

Un **DTO** (*Data Transfer Object*) es un objeto **sin lógica** que solo sirve para **transportar datos** entre capas. ¿Por qué no devolver la entidad directamente? Porque si el router recibe un `Alert`, podría llamar a `alert.resolve()` desde HTTP saltándose el caso de uso. Con un DTO, lo que sale de application es **solo lectura**.

```python
# app/application/dtos.py
from dataclasses import dataclass
from datetime import datetime
from typing import Generic, TypeVar
from uuid import UUID

from app.domain.enums import AlertStatus, AlertType, Severity

T = TypeVar("T")


# --- Lo que entra en un caso de uso (comandos) ------------------------
@dataclass(frozen=True, slots=True)
class CreateAlertCommand:
    type: AlertType
    severity: Severity
    title: str
    source: str
    confidence: float
    detected_at: datetime
    created_by: str


# --- Lo que sale de un caso de uso ------------------------------------
@dataclass(frozen=True, slots=True)
class DetectionDTO:
    source: str
    confidence: float
    detected_at: datetime


@dataclass(frozen=True, slots=True)
class AlertDTO:
    id: UUID
    type: AlertType
    severity: Severity
    status: AlertStatus
    title: str
    detection: DetectionDTO
    acknowledged_by: str | None


@dataclass(frozen=True, slots=True)
class PageDTO(Generic[T]):
    items: list[T]
    total: int
    page: int
    size: int
    pages: int
```

📖 [Data Transfer Object, de Martin Fowler](https://martinfowler.com/eaaCatalog/dataTransferObject.html) · [Genéricos en typing](https://docs.python.org/3/library/typing.html#generics)

### Mappers: `mappers.py`

Un **mapper** **traslada campos de un lado a otro**: de entidad a DTO, de una lista de entidades a una respuesta paginada, de una petición a objetos de aplicación…

Ojo con una trampa: el mapper **modelo de base de datos ↔ entidad** **no puede** vivir en application, porque application no puede importar SQLAlchemy. Ese va en **infrastructure** (lo verás en el repositorio). Y el mapper **DTO ↔ schema de Pydantic** va en **presentation**. Cada capa mapea lo que conoce.

```python
# app/application/mappers.py
from math import ceil

from app.application.dtos import AlertDTO, DetectionDTO, PageDTO
from app.domain.entities import Alert


def alert_to_dto(alert: Alert) -> AlertDTO:
    return AlertDTO(
        id=alert.id,
        type=alert.type,
        severity=alert.severity,
        status=alert.status,
        title=alert.title,
        detection=DetectionDTO(
            source=alert.detection.source,
            confidence=alert.detection.confidence,
            detected_at=alert.detection.detected_at,
        ),
        acknowledged_by=alert.acknowledged_by,
    )


def alerts_to_page(alerts: list[Alert], total: int, page: int, size: int) -> PageDTO[AlertDTO]:
    return PageDTO(
        items=[alert_to_dto(alert) for alert in alerts],
        total=total,
        page=page,
        size=size,
        pages=ceil(total / size) if total else 0,
    )
```

Escribir mappers a mano es aburrido pero **explícito**: si cambias un campo, el editor te avisa. Si tienes muchísimos, existen librerías como [py-automapper](https://github.com/anikolaienko/py-automapper) ([PyPI](https://pypi.org/project/py-automapper/)) que copian automáticamente los campos que se llaman igual.

### Excepciones de aplicación: `exceptions.py`

Hay cosas que pueden fallar en un caso de uso **sin que se rompa ninguna regla de negocio**: la alerta no existe, el servicio de auditoría está caído… Estas excepciones van **ya preparadas para convertirse en una respuesta HTTP**: llevan su código de estado y un código de error legible.

Usamos [`http.HTTPStatus`](https://docs.python.org/3/library/http.html#http.HTTPStatus), que es **librería estándar**, así que application sigue sin depender de FastAPI.

```python
# app/application/exceptions.py
from http import HTTPStatus
from uuid import UUID


class ApplicationError(Exception):
    status_code: HTTPStatus = HTTPStatus.INTERNAL_SERVER_ERROR
    code: str = "application_error"

    def __init__(self, message: str) -> None:
        super().__init__(message)
        self.message = message


class AlertNotFoundError(ApplicationError):
    status_code = HTTPStatus.NOT_FOUND
    code = "alert_not_found"

    def __init__(self, alert_id: UUID) -> None:
        super().__init__(f"No existe ninguna alerta con id {alert_id}")
        self.alert_id = alert_id


class AuditUnavailableError(ApplicationError):
    status_code = HTTPStatus.SERVICE_UNAVAILABLE
    code = "audit_unavailable"

    def __init__(self) -> None:
        super().__init__("El registro de auditoría no está disponible, inténtalo más tarde")
```

| Tipo de error | Ejemplo | Dónde se define | Código HTTP típico |
|---|---|---|---|
| Error de dominio | "No se puede reconocer una alerta resuelta" | `domain/exceptions.py` | 409 o 422 |
| Error de aplicación | "La alerta no existe" | `application/exceptions.py` | 404, 503… |
| Error de validación | "`confidence` debe ser ≤ 1" en el JSON | Pydantic (presentation) | 422 |

📖 [http.HTTPStatus](https://docs.python.org/3/library/http.html#http.HTTPStatus) · [Códigos de estado HTTP (MDN)](https://developer.mozilla.org/es/docs/Web/HTTP/Reference/Status)

### Utils: `utils.py`

Funciones auxiliares que **usan varios casos de uso**. Si solo la usa uno, déjala dentro de ese caso de uso.

```python
# app/application/utils.py
from datetime import UTC, datetime


def utc_now() -> datetime:
    """Fecha actual con zona horaria. Nunca uses datetime.now() sin zona."""
    return datetime.now(UTC)


def page_to_offset(page: int, size: int) -> int:
    """La página 1 empieza en el registro 0, la 2 en 'size', etc."""
    return (page - 1) * size
```

### Use cases: `use_cases.py`

Un **caso de uso** es **una cosa que el sistema sabe hacer**: obtener una alerta, listarlas, crear una, reconocerla. Cada uno es una clase con un único método público, `execute`, y recibe sus dependencias (las interfaces) en el constructor.

Son `async` porque casi todo lo que coordinan es I/O (base de datos, Redis, MongoDB), y con [asyncio](https://docs.python.org/3/library/asyncio.html) el servidor puede atender otras peticiones mientras espera. Para los logs usamos [Loguru](https://loguru.readthedocs.io/en/stable/).

```python
# app/application/use_cases.py
from collections.abc import Sequence
from uuid import UUID

from loguru import logger

from app.application.dtos import AlertDTO, CreateAlertCommand, PageDTO
from app.application.exceptions import AlertNotFoundError
from app.application.interfaces import AlertCache, AlertRepository, AuditLog
from app.application.mappers import alert_to_dto, alerts_to_page
from app.application.utils import page_to_offset, utc_now
from app.domain.entities import Alert
from app.domain.enums import AlertStatus, AuditAction
from app.domain.rules.base import SeverityRule
from app.domain.value_objects import AuditEntry, Detection


class GetAlertUseCase:
    def __init__(self, repository: AlertRepository, cache: AlertCache) -> None:
        self._repository = repository
        self._cache = cache

    async def execute(self, alert_id: UUID) -> AlertDTO:
        alert = await self._cache.get(alert_id)
        if alert is None:
            alert = await self._repository.get_by_id(alert_id)
            if alert is None:
                logger.warning("Alerta {} no encontrada", alert_id)
                raise AlertNotFoundError(alert_id)
            await self._cache.set(alert)
        return alert_to_dto(alert)


class ListAlertsUseCase:
    def __init__(self, repository: AlertRepository) -> None:
        self._repository = repository

    async def execute(
        self, *, status: AlertStatus | None, page: int, size: int
    ) -> PageDTO[AlertDTO]:
        alerts, total = await self._repository.find_all(
            status=status, offset=page_to_offset(page, size), limit=size
        )
        return alerts_to_page(alerts, total, page, size)


class CreateAlertUseCase:
    def __init__(
        self, repository: AlertRepository, audit: AuditLog, rules: Sequence[SeverityRule]
    ) -> None:
        self._repository = repository
        self._audit = audit
        self._rules = rules

    async def execute(self, command: CreateAlertCommand) -> AlertDTO:
        # 1. Construir objetos de dominio (aquí se validan las reglas)
        detection = Detection(command.source, command.confidence, command.detected_at)
        alert = Alert.create(command.type, command.severity, command.title, detection)
        alert.reclassify(self._rules)

        # 2. Guardar
        await self._repository.save(alert)

        # 3. Auditar
        await self._audit.record(
            AuditEntry(AuditAction.ALERT_CREATED, command.created_by, alert.id, utc_now())
        )
        logger.info("Alerta {} creada con severidad {}", alert.id, alert.severity)
        return alert_to_dto(alert)


class AcknowledgeAlertUseCase:
    def __init__(self, repository: AlertRepository, cache: AlertCache, audit: AuditLog) -> None:
        self._repository = repository
        self._cache = cache
        self._audit = audit

    async def execute(self, alert_id: UUID, user: str) -> AlertDTO:
        alert = await self._repository.get_by_id(alert_id)
        if alert is None:
            raise AlertNotFoundError(alert_id)

        alert.acknowledge(user)            # la regla la decide la entidad
        await self._repository.save(alert)
        await self._cache.delete(alert_id)  # la copia de la caché ya no es válida
        await self._audit.record(
            AuditEntry(AuditAction.ALERT_ACKNOWLEDGED, user, alert.id, utc_now())
        )
        logger.info("Alerta {} reconocida por {}", alert.id, user)
        return alert_to_dto(alert)
```

Lee `AcknowledgeAlertUseCase.execute` en voz alta: **buscar, reconocer, guardar, limpiar caché, auditar**. Es casi la descripción del requisito. No hay ni un `if status == ...`: esa decisión está en la entidad. Y no hay ni una línea de SQL ni de Redis: eso está detrás de las interfaces.

📖 [asyncio](https://docs.python.org/3/library/asyncio.html) · [Concurrencia y async/await en FastAPI](https://fastapi.tiangolo.com/es/async/) · [Loguru](https://loguru.readthedocs.io/en/stable/)

### Testear los casos de uso

Como el caso de uso depende de **interfaces**, en los tests le pasamos **implementaciones falsas en memoria** (*fakes*). Sin PostgreSQL, sin Redis, sin MongoDB:

```python
# tests/application/test_acknowledge_alert.py
from datetime import UTC, datetime
from uuid import UUID, uuid4

import pytest

from app.application.exceptions import AlertNotFoundError
from app.application.use_cases import AcknowledgeAlertUseCase
from app.domain.entities import Alert
from app.domain.enums import AlertStatus, AlertType, AuditAction, Severity
from app.domain.value_objects import AuditEntry, Detection


class FakeRepository:
    def __init__(self, *alerts: Alert) -> None:
        self.alerts = {alert.id: alert for alert in alerts}

    async def get_by_id(self, alert_id: UUID) -> Alert | None:
        return self.alerts.get(alert_id)

    async def find_all(self, *, status, offset, limit):  # no lo necesitamos aquí
        raise NotImplementedError

    async def save(self, alert: Alert) -> None:
        self.alerts[alert.id] = alert


class FakeCache:
    def __init__(self) -> None:
        self.deleted: list[UUID] = []

    async def get(self, alert_id: UUID) -> Alert | None:
        return None

    async def set(self, alert: Alert) -> None: ...

    async def delete(self, alert_id: UUID) -> None:
        self.deleted.append(alert_id)


class FakeAudit:
    def __init__(self) -> None:
        self.entries: list[AuditEntry] = []

    async def record(self, entry: AuditEntry) -> None:
        self.entries.append(entry)


@pytest.mark.asyncio
async def test_reconocer_guarda_limpia_cache_y_audita() -> None:
    detection = Detection("ids-sensor-01", 0.9, datetime.now(UTC))
    alert = Alert.create(AlertType.INTRUSION, Severity.HIGH, "SSH por fuerza bruta", detection)
    repository, cache, audit = FakeRepository(alert), FakeCache(), FakeAudit()

    result = await AcknowledgeAlertUseCase(repository, cache, audit).execute(alert.id, "astrid")

    assert result.status is AlertStatus.ACKNOWLEDGED
    assert cache.deleted == [alert.id]
    assert audit.entries[0].action is AuditAction.ALERT_ACKNOWLEDGED


@pytest.mark.asyncio
async def test_reconocer_una_alerta_que_no_existe() -> None:
    use_case = AcknowledgeAlertUseCase(FakeRepository(), FakeCache(), FakeAudit())
    with pytest.raises(AlertNotFoundError):
        await use_case.execute(uuid4(), "astrid")
```

📖 [pytest](https://docs.pytest.org/en/stable/) · [pytest-asyncio](https://pytest-asyncio.readthedocs.io/en/latest/)

---

## 3. Infrastructure: los detalles técnicos

Aquí vive **la tecnología**: SQLAlchemy, Redis, MongoDB, variables de entorno… Infraestructura **implementa las interfaces** que definió application. Es la única capa que sabe que existe PostgreSQL.

| Carpeta | Qué contiene | Implementa |
|---|---|---|
| `config.py` | Configuración leída de variables de entorno | — |
| `database.py` | Conexión a la base de datos y sesiones | — |
| `models/` | Cómo son las **tablas** | — |
| `repositories/` | Leer y guardar entidades en la base de datos | `AlertRepository` |
| `caches/` | Copia temporal rápida | `AlertCache` |
| `services/` | Cualquier otro sistema externo: auditoría, email, otra API… | `AuditLog` |

### Configuración: `config.py`

Las URLs y contraseñas **nunca van en el código**: se leen de variables de entorno (o de un `.env` que **no** se sube a Git). [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) lo hace por nosotros:

```python
# app/infrastructure/config.py
from functools import lru_cache

from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env")

    database_url: str = "postgresql+asyncpg://app:app@localhost:5432/alerts"
    redis_url: str = "redis://localhost:6379/0"
    mongo_url: str = "mongodb://localhost:27017"
    mongo_db: str = "audit"
    cache_ttl_seconds: int = 300


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

Cada campo se rellena con la variable de entorno del mismo nombre (`DATABASE_URL`, `REDIS_URL`…). `@lru_cache` hace que el archivo se lea una sola vez.

📖 [Settings en FastAPI](https://fastapi.tiangolo.com/es/advanced/settings/) · [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)

### Base de datos: `database.py`

```python
# app/infrastructure/database.py
from sqlalchemy.ext.asyncio import async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase

from app.infrastructure.config import get_settings


class Base(DeclarativeBase):
    """Clase base de todos los modelos."""


engine = create_async_engine(get_settings().database_url, pool_pre_ping=True)
SessionFactory = async_sessionmaker(engine, expire_on_commit=False)
```

- El **engine** gestiona el *pool* de conexiones. Se crea **una vez** para toda la aplicación.
- **`SessionFactory`** crea una **sesión** por petición: es la "conversación" con la base de datos.

📖 [SQLAlchemy asyncio](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)

### Models: `models/`

Un **modelo** describe **cómo es una tabla**. No es lo mismo que la entidad, y es normal que sean distintos: la entidad tiene la detección como un objeto (`Detection`), pero en la tabla la guardamos en tres columnas planas.

```python
# app/infrastructure/models/alert_model.py
import uuid
from datetime import datetime

from sqlalchemy import DateTime, String, Uuid
from sqlalchemy.orm import Mapped, mapped_column

from app.infrastructure.database import Base


class AlertModel(Base):
    __tablename__ = "alerts"

    id: Mapped[uuid.UUID] = mapped_column(Uuid, primary_key=True)
    type: Mapped[str] = mapped_column(String(20))
    severity: Mapped[str] = mapped_column(String(10), index=True)
    status: Mapped[str] = mapped_column(String(15), index=True)
    title: Mapped[str] = mapped_column(String(200))
    detection_source: Mapped[str] = mapped_column(String(100))
    detection_confidence: Mapped[float]
    detected_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), index=True)
    acknowledged_by: Mapped[str | None] = mapped_column(String(100))
```

Con el estilo de SQLAlchemy 2.0, `Mapped[str | None]` ya indica que la columna admite `NULL`. Para crear y modificar las tablas en serio se usa [Alembic](https://alembic.sqlalchemy.org/en/latest/tutorial.html) (migraciones), que también vive en infraestructura.

| | Entidad (`Alert`) | Modelo (`AlertModel`) |
|---|---|---|
| Capa | domain | infrastructure |
| Depende de | Nada | SQLAlchemy |
| Representa | Un concepto del negocio y sus reglas | Una fila de una tabla |
| Valida | Reglas de negocio | Tipos y restricciones de la base de datos |

📖 [Declarar tablas con Mapped](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html) · [Tutorial unificado de SQLAlchemy 2.0](https://docs.sqlalchemy.org/en/20/tutorial/index.html)

### Repositories: `repositories/`

El **repositorio** implementa `AlertRepository`. Para el resto del sistema, es como una **colección de alertas** en memoria: le pides una alerta y te da una entidad `Alert`, sin que sepas que detrás hay SQL. Aquí viven también los **mappers modelo ↔ entidad**.

```python
# app/infrastructure/repositories/alert_repository.py
from uuid import UUID

from sqlalchemy import func, select
from sqlalchemy.ext.asyncio import AsyncSession

from app.domain.entities import Alert
from app.domain.enums import AlertStatus, AlertType, Severity
from app.domain.value_objects import Detection
from app.infrastructure.models.alert_model import AlertModel


# --- Mappers modelo <-> entidad ---------------------------------------
def _to_entity(model: AlertModel) -> Alert:
    return Alert(
        id=model.id,
        type=AlertType(model.type),
        severity=Severity(model.severity),
        status=AlertStatus(model.status),
        title=model.title,
        detection=Detection(model.detection_source, model.detection_confidence, model.detected_at),
        acknowledged_by=model.acknowledged_by,
    )


def _to_model(alert: Alert) -> AlertModel:
    return AlertModel(
        id=alert.id,
        type=alert.type.value,
        severity=alert.severity.value,
        status=alert.status.value,
        title=alert.title,
        detection_source=alert.detection.source,
        detection_confidence=alert.detection.confidence,
        detected_at=alert.detection.detected_at,
        acknowledged_by=alert.acknowledged_by,
    )


# --- Repositorio ------------------------------------------------------
class SqlAlchemyAlertRepository:
    def __init__(self, session: AsyncSession) -> None:
        self._session = session

    async def get_by_id(self, alert_id: UUID) -> Alert | None:
        model = await self._session.get(AlertModel, alert_id)
        return _to_entity(model) if model else None

    async def find_all(
        self, *, status: AlertStatus | None, offset: int, limit: int
    ) -> tuple[list[Alert], int]:
        query = select(AlertModel)
        if status is not None:
            query = query.where(AlertModel.status == status.value)

        total = await self._session.scalar(select(func.count()).select_from(query.subquery()))
        models = await self._session.scalars(
            query.order_by(AlertModel.detected_at.desc()).offset(offset).limit(limit)
        )
        return [_to_entity(model) for model in models], total or 0

    async def save(self, alert: Alert) -> None:
        await self._session.merge(_to_model(alert))  # inserta o actualiza
        await self._session.commit()
```

Fíjate en que `SqlAlchemyAlertRepository` **no hereda** de `AlertRepository`: cumple el `Protocol` porque tiene los mismos métodos con las mismas firmas. Y cuando `_to_entity` crea la `Alert`, se ejecuta su `__post_init__`: **si la base de datos tuviera un dato corrupto, el dominio lo detectaría**.

📖 [Repository, de Martin Fowler](https://martinfowler.com/eaaCatalog/repository.html) · [Consultas con SQLAlchemy 2.0](https://docs.sqlalchemy.org/en/20/tutorial/data_select.html)

### Caches: `caches/`

La **caché** implementa `AlertCache` con **Redis**. Guardamos la alerta como JSON durante unos minutos (**TTL**, *time to live*). Este patrón (mirar primero en la caché y, si no está, ir a la base de datos y guardar una copia) se llama **cache-aside**, y es justo lo que hace `GetAlertUseCase`.

Una buena práctica: **si Redis falla, la aplicación no debe caerse**. La caché es una optimización, no la fuente de verdad, así que capturamos el error, lo registramos y seguimos.

```python
# app/infrastructure/caches/alert_cache.py
import json
from datetime import datetime
from uuid import UUID

from loguru import logger
from redis.asyncio import Redis
from redis.exceptions import RedisError

from app.domain.entities import Alert
from app.domain.enums import AlertStatus, AlertType, Severity
from app.domain.value_objects import Detection


def _serialize(alert: Alert) -> str:
    return json.dumps({
        "id": str(alert.id),
        "type": alert.type.value,
        "severity": alert.severity.value,
        "status": alert.status.value,
        "title": alert.title,
        "source": alert.detection.source,
        "confidence": alert.detection.confidence,
        "detected_at": alert.detection.detected_at.isoformat(),
        "acknowledged_by": alert.acknowledged_by,
    })


def _deserialize(raw: str) -> Alert:
    data = json.loads(raw)
    return Alert(
        id=UUID(data["id"]),
        type=AlertType(data["type"]),
        severity=Severity(data["severity"]),
        status=AlertStatus(data["status"]),
        title=data["title"],
        detection=Detection(
            data["source"], data["confidence"], datetime.fromisoformat(data["detected_at"])
        ),
        acknowledged_by=data["acknowledged_by"],
    )


class RedisAlertCache:
    def __init__(self, client: Redis, ttl_seconds: int) -> None:
        self._client = client
        self._ttl = ttl_seconds

    @staticmethod
    def _key(alert_id: UUID) -> str:
        return f"alert:{alert_id}"

    async def get(self, alert_id: UUID) -> Alert | None:
        try:
            raw = await self._client.get(self._key(alert_id))
        except RedisError:
            logger.exception("Redis no responde; se sigue sin caché")
            return None
        return _deserialize(raw) if raw else None

    async def set(self, alert: Alert) -> None:
        try:
            await self._client.set(self._key(alert.id), _serialize(alert), ex=self._ttl)
        except RedisError:
            logger.exception("No se pudo guardar la alerta {} en caché", alert.id)

    async def delete(self, alert_id: UUID) -> None:
        try:
            await self._client.delete(self._key(alert_id))
        except RedisError:
            logger.exception("No se pudo borrar la alerta {} de la caché", alert_id)
```

📖 [redis-py](https://redis.readthedocs.io/en/stable/) · [Ejemplos con asyncio](https://redis.readthedocs.io/en/stable/examples/asyncio_examples.html) · [Guía de redis-py en redis.io](https://redis.io/docs/latest/develop/clients/redis-py/)

### Services: `services/`

Un **servicio de infraestructura** es cualquier otra cosa externa que no sea "guardar entidades": enviar emails, llamar a otra API, subir archivos a S3… o, en nuestro caso, **escribir en el registro de auditoría en MongoDB**.

Aquí sí queremos que el fallo se note: si no se puede auditar, no queremos fingir que todo fue bien. Traducimos el error técnico de MongoDB a un error de aplicación (`AuditUnavailableError`), que luego será un **503**. Infrastructure puede importar de application, así que no rompemos la regla de dependencia.

```python
# app/infrastructure/services/audit_service.py
from pymongo import AsyncMongoClient
from pymongo.errors import PyMongoError

from app.application.exceptions import AuditUnavailableError
from app.domain.value_objects import AuditEntry


class MongoAuditLog:
    def __init__(self, client: AsyncMongoClient, database: str) -> None:
        self._collection = client[database]["audit_entries"]

    async def record(self, entry: AuditEntry) -> None:
        try:
            await self._collection.insert_one({
                "action": entry.action.value,
                "actor": entry.actor,
                "alert_id": str(entry.alert_id),
                "occurred_at": entry.occurred_at,
            })
        except PyMongoError as exc:
            raise AuditUnavailableError() from exc
```

Usamos el cliente asíncrono oficial de PyMongo (`AsyncMongoClient`), que sustituye al antiguo Motor.

📖 [PyMongo](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/) · [PyMongo en Read the Docs](https://pymongo.readthedocs.io/en/stable/)

> **La prueba de fuego de una buena arquitectura:** si mañana decides guardar la auditoría en PostgreSQL en lugar de MongoDB, solo escribes una clase nueva `PostgresAuditLog` con un método `record` y cambias **una línea** en `dependencies.py`. Ni el dominio ni los casos de uso se enteran.

---

## 4. Presentation: la capa HTTP

La presentación es **la puerta de entrada**. Recibe la petición HTTP, valida el JSON, llama al caso de uso y convierte el resultado (o el error) en una respuesta HTTP. **No contiene lógica de negocio**: si ves un `if alert.status == ...` en un router, algo va mal.

| Archivo | Qué contiene |
|---|---|
| `schemas/` | Modelos de **Pydantic**: forma del JSON que entra y sale |
| `routers/` | Los **endpoints** (`APIRouter`) |
| `dependencies.py` | Cómo se construye cada pieza (**`Depends`**) |
| `docs.py` | Metadatos de **OpenAPI**: descripción, tags, respuestas de error |
| `error_handlers.py` | Excepciones de dominio y de aplicación → respuestas HTTP |

### Schemas: `schemas/`

Los **schemas** describen **el contrato HTTP**: qué JSON acepta cada endpoint y qué JSON devuelve. Pydantic valida los tipos y los rangos **antes** de que la petición llegue al caso de uso, y FastAPI los usa para generar la documentación [OpenAPI]({% post_url 2026-11-10-openapi %}) automáticamente.

```python
# app/presentation/schemas/alert_schemas.py
from datetime import datetime
from typing import Generic, TypeVar
from uuid import UUID

from pydantic import AwareDatetime, BaseModel, ConfigDict, Field

from app.domain.enums import AlertStatus, AlertType, Severity

T = TypeVar("T")


# --- Lo que entra -----------------------------------------------------
class DetectionIn(BaseModel):
    source: str = Field(min_length=1, max_length=100, examples=["ids-sensor-01"])
    confidence: float = Field(ge=0, le=1, examples=[0.92])
    detected_at: AwareDatetime = Field(examples=["2026-12-25T09:30:00Z"])


class AlertCreate(BaseModel):
    type: AlertType
    severity: Severity
    title: str = Field(min_length=1, max_length=200, examples=["Troyano en el portátil de RR. HH."])
    detection: DetectionIn


# --- Lo que sale ------------------------------------------------------
class DetectionOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    source: str
    confidence: float
    detected_at: datetime


class AlertResponse(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: UUID
    type: AlertType
    severity: Severity
    status: AlertStatus
    title: str
    detection: DetectionOut
    acknowledged_by: str | None


class PageResponse(BaseModel, Generic[T]):
    model_config = ConfigDict(from_attributes=True)

    items: list[T]
    total: int
    page: int
    size: int
    pages: int


class ErrorResponse(BaseModel):
    code: str = Field(examples=["alert_not_found"])
    message: str = Field(examples=["No existe ninguna alerta con id ..."])
```

- **`from_attributes=True`** permite crear el schema directamente desde un objeto (nuestro DTO) con `AlertResponse.model_validate(dto)`. Es el **mapper DTO → schema**.
- **`AwareDatetime`** rechaza fechas sin zona horaria, así el error sale como un 422 claro en lugar de un error de dominio.
- **Schema ≠ entidad ≠ modelo.** Puede parecer repetido, pero cada uno cambia por un motivo distinto: el schema cuando cambia la API pública, la entidad cuando cambian las reglas y el modelo cuando cambia la tabla.

📖 [Request body](https://fastapi.tiangolo.com/es/tutorial/body/) · [Response model](https://fastapi.tiangolo.com/es/tutorial/response-model/) · [Modelos de Pydantic](https://docs.pydantic.dev/latest/concepts/models/) · [Fields](https://docs.pydantic.dev/latest/concepts/fields/)

### Dependencies: `dependencies.py`

Este archivo es el **pegamento**: decide **qué implementación concreta** recibe cada caso de uso. Es el único sitio donde application e infrastructure se encuentran, gracias al sistema de [inyección de dependencias de FastAPI](https://fastapi.tiangolo.com/es/tutorial/dependencies/) (`Depends`).

```python
# app/presentation/dependencies.py
from collections.abc import AsyncIterator
from typing import Annotated

from fastapi import Depends, Header, HTTPException, Request, status
from pymongo import AsyncMongoClient
from redis.asyncio import Redis
from sqlalchemy.ext.asyncio import AsyncSession

from app.application.interfaces import AlertCache, AlertRepository, AuditLog
from app.application.use_cases import (
    AcknowledgeAlertUseCase,
    CreateAlertUseCase,
    GetAlertUseCase,
    ListAlertsUseCase,
)
from app.domain.rules.base import SeverityRule
from app.domain.rules.critical_malware import CriticalMalwareRule
from app.domain.rules.low_confidence import LowConfidenceRule
from app.infrastructure.caches.alert_cache import RedisAlertCache
from app.infrastructure.config import Settings, get_settings
from app.infrastructure.database import SessionFactory
from app.infrastructure.repositories.alert_repository import SqlAlchemyAlertRepository
from app.infrastructure.services.audit_service import MongoAuditLog

SettingsDep = Annotated[Settings, Depends(get_settings)]


# --- Recursos técnicos ------------------------------------------------
async def get_session() -> AsyncIterator[AsyncSession]:
    """Una sesión de base de datos por petición, que se cierra al terminar."""
    async with SessionFactory() as session:
        yield session


def get_redis(request: Request) -> Redis:
    return request.app.state.redis  # creado una sola vez en el lifespan (main.py)


def get_mongo(request: Request) -> AsyncMongoClient:
    return request.app.state.mongo


# --- Implementaciones de las interfaces -------------------------------
def get_alert_repository(
    session: Annotated[AsyncSession, Depends(get_session)],
) -> AlertRepository:
    return SqlAlchemyAlertRepository(session)


def get_alert_cache(
    redis: Annotated[Redis, Depends(get_redis)], settings: SettingsDep
) -> AlertCache:
    return RedisAlertCache(redis, settings.cache_ttl_seconds)


def get_audit_log(
    mongo: Annotated[AsyncMongoClient, Depends(get_mongo)], settings: SettingsDep
) -> AuditLog:
    return MongoAuditLog(mongo, settings.mongo_db)


def get_severity_rules() -> list[SeverityRule]:
    return [CriticalMalwareRule(), LowConfidenceRule()]  # el orden importa


RepositoryDep = Annotated[AlertRepository, Depends(get_alert_repository)]
CacheDep = Annotated[AlertCache, Depends(get_alert_cache)]
AuditDep = Annotated[AuditLog, Depends(get_audit_log)]


# --- Casos de uso -----------------------------------------------------
def get_get_alert_use_case(repository: RepositoryDep, cache: CacheDep) -> GetAlertUseCase:
    return GetAlertUseCase(repository, cache)


def get_list_alerts_use_case(repository: RepositoryDep) -> ListAlertsUseCase:
    return ListAlertsUseCase(repository)


def get_create_alert_use_case(
    repository: RepositoryDep,
    audit: AuditDep,
    rules: Annotated[list[SeverityRule], Depends(get_severity_rules)],
) -> CreateAlertUseCase:
    return CreateAlertUseCase(repository, audit, rules)


def get_acknowledge_alert_use_case(
    repository: RepositoryDep, cache: CacheDep, audit: AuditDep
) -> AcknowledgeAlertUseCase:
    return AcknowledgeAlertUseCase(repository, cache, audit)


# --- Usuario actual ---------------------------------------------------
async def get_current_user(x_user: Annotated[str | None, Header()] = None) -> str:
    """Simplificado para el ejemplo. En una API real, aquí se valida un JWT."""
    if not x_user:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Falta la cabecera X-User")
    return x_user


CurrentUser = Annotated[str, Depends(get_current_user)]
```

FastAPI resuelve la cadena entera por ti: para crear `AcknowledgeAlertUseCase` necesita un repositorio, que necesita una sesión, que se abre con `get_session`… Y al terminar la petición, cierra la sesión gracias al `yield`.

En una API real, `get_current_user` validaría un [token JWT]({% post_url 2026-11-09-jwt %}) en lugar de fiarse de una cabecera.

📖 [Dependencias](https://fastapi.tiangolo.com/es/tutorial/dependencies/) · [Dependencias con yield](https://fastapi.tiangolo.com/es/tutorial/dependencies/dependencies-with-yield/) · [Sub-dependencias](https://fastapi.tiangolo.com/es/tutorial/dependencies/sub-dependencies/) · [Seguridad con OAuth2 y JWT](https://fastapi.tiangolo.com/es/tutorial/security/oauth2-jwt/)

### Docs: `docs.py`

FastAPI genera la documentación de [Swagger]({% post_url 2026-11-09-swagger %}) sola, pero puedes **enriquecerla**: descripción general, explicación de cada grupo de endpoints (tags) y **qué errores puede devolver cada endpoint**. Tenerlo en su propio archivo deja los routers limpios.

```python
# app/presentation/docs.py
from typing import Any

from app.presentation.schemas.alert_schemas import ErrorResponse

API_TITLE = "Alerts API"
API_VERSION = "1.0.0"
API_DESCRIPTION = """
API para gestionar **alertas de seguridad**.

* Consultar y listar alertas.
* Crear alertas: la severidad puede reclasificarse según las reglas de negocio.
* Reconocer alertas. Cada acción queda **auditada**.
"""

TAGS_METADATA = [
    {
        "name": "alerts",
        "description": "Operaciones sobre alertas de seguridad.",
        "externalDocs": {
            "description": "Guía de códigos de estado HTTP",
            "url": "https://developer.mozilla.org/es/docs/Web/HTTP/Reference/Status",
        },
    },
]

NOT_FOUND: dict[int | str, dict[str, Any]] = {
    404: {"model": ErrorResponse, "description": "La alerta no existe"},
}
CONFLICT: dict[int | str, dict[str, Any]] = {
    409: {"model": ErrorResponse, "description": "El cambio de estado no está permitido"},
}
UNAUTHORIZED: dict[int | str, dict[str, Any]] = {
    401: {"description": "Falta identificar al usuario"},
}
AUDIT_DOWN: dict[int | str, dict[str, Any]] = {
    503: {"model": ErrorResponse, "description": "El registro de auditoría no está disponible"},
}
```

📖 [Metadatos y URLs de la documentación](https://fastapi.tiangolo.com/es/tutorial/metadata/) · [Respuestas adicionales en OpenAPI](https://fastapi.tiangolo.com/es/advanced/additional-responses/) · [Configuración de operaciones](https://fastapi.tiangolo.com/es/tutorial/path-operation-configuration/)

### Routers: `routers/`

Los **routers** son los endpoints. Cada función hace **siempre lo mismo**: recibir datos validados → convertirlos a lo que espera el caso de uso → ejecutar → convertir el DTO en schema. Tres o cuatro líneas.

```python
# app/presentation/routers/alert_router.py
from typing import Annotated
from uuid import UUID

from fastapi import APIRouter, Depends, Query, status

from app.application.dtos import CreateAlertCommand
from app.application.use_cases import (
    AcknowledgeAlertUseCase,
    CreateAlertUseCase,
    GetAlertUseCase,
    ListAlertsUseCase,
)
from app.domain.enums import AlertStatus
from app.presentation.dependencies import (
    CurrentUser,
    get_acknowledge_alert_use_case,
    get_create_alert_use_case,
    get_get_alert_use_case,
    get_list_alerts_use_case,
)
from app.presentation.docs import AUDIT_DOWN, CONFLICT, NOT_FOUND, UNAUTHORIZED
from app.presentation.schemas.alert_schemas import AlertCreate, AlertResponse, PageResponse

router = APIRouter(prefix="/alerts", tags=["alerts"])


@router.get("", summary="Listar alertas")
async def list_alerts(
    use_case: Annotated[ListAlertsUseCase, Depends(get_list_alerts_use_case)],
    status_filter: Annotated[AlertStatus | None, Query(alias="status")] = None,
    page: Annotated[int, Query(ge=1)] = 1,
    size: Annotated[int, Query(ge=1, le=100)] = 20,
) -> PageResponse[AlertResponse]:
    result = await use_case.execute(status=status_filter, page=page, size=size)
    return PageResponse[AlertResponse].model_validate(result)


@router.get("/{alert_id}", summary="Obtener una alerta", responses=NOT_FOUND)
async def get_alert(
    alert_id: UUID,
    use_case: Annotated[GetAlertUseCase, Depends(get_get_alert_use_case)],
) -> AlertResponse:
    result = await use_case.execute(alert_id)
    return AlertResponse.model_validate(result)


@router.post(
    "",
    status_code=status.HTTP_201_CREATED,
    summary="Crear una alerta",
    responses={**UNAUTHORIZED, **AUDIT_DOWN},
)
async def create_alert(
    body: AlertCreate,
    user: CurrentUser,
    use_case: Annotated[CreateAlertUseCase, Depends(get_create_alert_use_case)],
) -> AlertResponse:
    command = CreateAlertCommand(
        type=body.type,
        severity=body.severity,
        title=body.title,
        source=body.detection.source,
        confidence=body.detection.confidence,
        detected_at=body.detection.detected_at,
        created_by=user,
    )
    result = await use_case.execute(command)
    return AlertResponse.model_validate(result)


@router.post(
    "/{alert_id}/acknowledge",
    summary="Reconocer una alerta",
    description="Marca la alerta como reconocida por el usuario actual. "
    "Solo se pueden reconocer alertas abiertas.",
    responses={**NOT_FOUND, **CONFLICT, **UNAUTHORIZED, **AUDIT_DOWN},
)
async def acknowledge_alert(
    alert_id: UUID,
    user: CurrentUser,
    use_case: Annotated[AcknowledgeAlertUseCase, Depends(get_acknowledge_alert_use_case)],
) -> AlertResponse:
    result = await use_case.execute(alert_id, user)
    return AlertResponse.model_validate(result)
```

- El tipo de retorno (`-> AlertResponse`) hace de `response_model`: FastAPI valida y documenta la respuesta con él.
- `Query(alias="status")` evita que el parámetro se llame `status` dentro de la función y pise el módulo `status` de FastAPI.
- Fíjate en que **ningún router tiene un `try/except`**. Los errores se gestionan en un solo sitio.

📖 [Aplicaciones más grandes con APIRouter](https://fastapi.tiangolo.com/es/tutorial/bigger-applications/) · [Parámetros de ruta](https://fastapi.tiangolo.com/es/tutorial/path-params/) · [Parámetros de query y validaciones](https://fastapi.tiangolo.com/es/tutorial/query-params-str-validations/) · [Código de estado de respuesta](https://fastapi.tiangolo.com/es/tutorial/response-status-code/)

### Error handlers: `error_handlers.py`

Aquí convertimos **excepciones en respuestas HTTP**, todas con el mismo formato (`ErrorResponse`). Las excepciones de aplicación ya traen su código de estado; las de dominio las traducimos nosotros.

```python
# app/presentation/error_handlers.py
from fastapi import FastAPI, Request, status
from fastapi.responses import JSONResponse

from app.application.exceptions import ApplicationError
from app.domain.exceptions import DomainError, InvalidStatusTransitionError


def _error(status_code: int, code: str, message: str) -> JSONResponse:
    return JSONResponse(status_code=status_code, content={"code": code, "message": message})


def register_error_handlers(app: FastAPI) -> None:
    @app.exception_handler(ApplicationError)
    async def handle_application_error(request: Request, exc: ApplicationError) -> JSONResponse:
        return _error(exc.status_code, exc.code, exc.message)

    @app.exception_handler(InvalidStatusTransitionError)
    async def handle_transition_error(
        request: Request, exc: InvalidStatusTransitionError
    ) -> JSONResponse:
        return _error(status.HTTP_409_CONFLICT, "invalid_status_transition", str(exc))

    @app.exception_handler(DomainError)
    async def handle_domain_error(request: Request, exc: DomainError) -> JSONResponse:
        return _error(status.HTTP_422_UNPROCESSABLE_ENTITY, "business_rule_violated", str(exc))
```

Starlette busca el manejador **más específico** recorriendo la jerarquía de clases, así que `InvalidStatusTransitionError` acaba en el 409 aunque también sea un `DomainError`.

📖 [Manejo de errores en FastAPI](https://fastapi.tiangolo.com/es/tutorial/handling-errors/) · [Códigos de estado HTTP (MDN)](https://developer.mozilla.org/es/docs/Web/HTTP/Reference/Status)

### Juntándolo todo: `main.py`

`main.py` es la **raíz de composición**: crea la aplicación, abre las conexiones compartidas al arrancar (*lifespan*), las cierra al apagar y registra routers y manejadores de errores.

```python
# app/main.py
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

from fastapi import FastAPI
from pymongo import AsyncMongoClient
from redis.asyncio import Redis

from app.infrastructure.config import get_settings
from app.infrastructure.database import engine
from app.presentation.docs import API_DESCRIPTION, API_TITLE, API_VERSION, TAGS_METADATA
from app.presentation.error_handlers import register_error_handlers
from app.presentation.routers import alert_router


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    settings = get_settings()
    app.state.redis = Redis.from_url(settings.redis_url, decode_responses=True)
    app.state.mongo = AsyncMongoClient(settings.mongo_url)
    yield  # aquí la aplicación atiende peticiones
    await app.state.redis.aclose()
    await app.state.mongo.close()
    await engine.dispose()


app = FastAPI(
    title=API_TITLE,
    description=API_DESCRIPTION,
    version=API_VERSION,
    openapi_tags=TAGS_METADATA,
    lifespan=lifespan,
)
register_error_handlers(app)
app.include_router(alert_router.router)
```

Lo arrancas con `fastapi dev app/main.py` y en `http://localhost:8000/docs` tienes Swagger con todos los endpoints, sus ejemplos y sus posibles errores.

📖 [Lifespan events](https://fastapi.tiangolo.com/es/advanced/events/) · [FastAPI CLI](https://fastapi.tiangolo.com/es/fastapi-cli/)

### Testear la presentación

Con [`dependency_overrides`](https://fastapi.tiangolo.com/es/advanced/testing-dependencies/) sustituimos el caso de uso real por uno falso y comprobamos **solo lo HTTP**: rutas, códigos de estado y formato del JSON.

```python
# tests/presentation/test_alert_router.py
from uuid import uuid4

from fastapi.testclient import TestClient

from app.application.exceptions import AlertNotFoundError
from app.main import app
from app.presentation.dependencies import get_get_alert_use_case


class NotFoundUseCase:
    async def execute(self, alert_id):
        raise AlertNotFoundError(alert_id)


def test_alerta_inexistente_devuelve_404() -> None:
    app.dependency_overrides[get_get_alert_use_case] = NotFoundUseCase
    client = TestClient(app)  # sin "with": no se ejecuta el lifespan ni se conecta a nada

    response = client.get(f"/alerts/{uuid4()}")

    assert response.status_code == 404
    assert response.json()["code"] == "alert_not_found"
    app.dependency_overrides.clear()
```

📖 [Testing en FastAPI](https://fastapi.tiangolo.com/es/tutorial/testing/) · [Sobrescribir dependencias en tests](https://fastapi.tiangolo.com/es/advanced/testing-dependencies/)

---

## El viaje completo de una petición

Así recorre las capas un `POST /alerts/{id}/acknowledge`:

```text
Cliente ──POST /alerts/7f3c.../acknowledge  (X-User: astrid)
   │
   ▼
PRESENTATION
   ├─ router: valida el UUID de la ruta (FastAPI)
   ├─ dependencies: get_current_user → "astrid"
   ├─ dependencies: construye AcknowledgeAlertUseCase con
   │                SqlAlchemyAlertRepository + RedisAlertCache + MongoAuditLog
   ▼
APPLICATION
   └─ AcknowledgeAlertUseCase.execute(id, "astrid")
        ├─ repository.get_by_id(id) ─────────► INFRASTRUCTURE: SELECT en PostgreSQL
        │                                          └─ _to_entity → Alert
        ├─ alert.acknowledge("astrid") ───────► DOMAIN: ¿está abierta? → sí, cambia estado
        ├─ repository.save(alert) ────────────► INFRASTRUCTURE: UPDATE + COMMIT
        ├─ cache.delete(id) ──────────────────► INFRASTRUCTURE: DEL en Redis
        ├─ audit.record(AuditEntry) ──────────► INFRASTRUCTURE: insert_one en MongoDB
        └─ return alert_to_dto(alert)
   ▼
PRESENTATION
   └─ AlertResponse.model_validate(dto) ─► 200 OK + JSON

Si la alerta ya estaba resuelta:
   DOMAIN lanza InvalidStatusTransitionError ─► error_handlers ─► 409 Conflict
```

## ¿Dónde va esto? Chuleta rápida

| Quiero… | Capa | Archivo |
|---|---|---|
| Añadir un nuevo tipo de alerta | domain | `enums.py` |
| Impedir que se resuelva una alerta sin reconocer | domain | `entities.py` (método `resolve`) |
| Una nueva regla de severidad | domain | `rules/nueva_regla.py` |
| Un nuevo flujo: "resolver una alerta y notificar por email" | application | `use_cases.py` |
| Necesito enviar emails | application + infrastructure | contrato en `interfaces.py`, implementación en `services/` |
| Añadir una columna a la tabla | infrastructure | `models/` + migración de Alembic |
| Cambiar el TTL de la caché | infrastructure | `config.py` / variable de entorno |
| Cambiar el nombre de un campo del JSON | presentation | `schemas/` |
| Nuevo endpoint | presentation | `routers/` + `dependencies.py` |
| Documentar un error 409 | presentation | `docs.py` |

## Errores comunes

- **Poner lógica de negocio en el router.** `if alert.status == "resolved": raise HTTPException(409)` en un endpoint. Esa regla es del dominio y debe estar en la entidad.
- **Importar SQLAlchemy o Pydantic en el dominio.** En cuanto el dominio depende de una librería, ya no puedes testearlo ni cambiar de tecnología sin tocarlo.
- **Lanzar `HTTPException` desde un caso de uso.** Application no sabe nada de HTTP. Lanza una `ApplicationError` y deja que presentation la traduzca.
- **Devolver modelos de SQLAlchemy desde el repositorio.** El repositorio devuelve **entidades**. Si no, la base de datos se cuela en todas las capas.
- **Entidades anémicas.** Dataclasses que solo tienen datos y toda la lógica está en los casos de uso. Si tu entidad no tiene ningún método, probablemente las reglas se te han escapado a otra capa.
- **Crear el cliente de Redis en cada petición.** Los clientes y el *pool* de conexiones se crean **una vez** en el `lifespan`.
- **Usarlo todo para un CRUD de tres endpoints.** Esta arquitectura brilla cuando hay **reglas de negocio** y varias tecnologías. Para una API pequeña, puede ser demasiado. Empieza simple y separa capas cuando el código te lo pida.

## Ventajas y desventajas

**Ventajas:**

- **Tests rápidos y fáciles**: el dominio y los casos de uso se prueban sin infraestructura.
- **Cambiar de tecnología es barato**: solo tocas infraestructura y una línea de `dependencies.py`.
- **Cada cosa tiene su sitio**: cualquier persona del equipo sabe dónde buscar.
- **Las reglas de negocio están juntas y a la vista**, no repartidas por veinte endpoints.

**Desventajas:**

- **Más archivos y más código** (mappers, DTOs, interfaces…).
- **Curva de aprendizaje**: al principio cuesta decidir dónde va cada cosa.
- **Puede ser excesivo** para proyectos pequeños o prototipos.

## Documentación oficial y tutoriales

Casi toda la documentación está en inglés; donde existe versión en español (como en FastAPI), te dejo esa.

**Python (librería estándar)**

- 📦 [dataclasses](https://docs.python.org/3/library/dataclasses.html) y la [PEP 557](https://peps.python.org/pep-0557/): entidades y value objects.
- 🔢 [enum](https://docs.python.org/3/library/enum.html) y el [Enum HOWTO](https://docs.python.org/3/howto/enum.html).
- 🔌 [typing.Protocol](https://docs.python.org/3/library/typing.html#typing.Protocol), la [PEP 544](https://peps.python.org/pep-0544/) y los [Protocols en mypy](https://mypy.readthedocs.io/en/stable/protocols.html).
- 🧱 [abc: clases abstractas](https://docs.python.org/3/library/abc.html).
- ⚠️ [Tutorial de errores y excepciones](https://docs.python.org/3/tutorial/errors.html) y [excepciones integradas](https://docs.python.org/3/library/exceptions.html).
- ⏳ [asyncio](https://docs.python.org/3/library/asyncio.html).
- 🌐 [http.HTTPStatus](https://docs.python.org/3/library/http.html#http.HTTPStatus).

**FastAPI** (en español)

- 🚀 [Tutorial oficial de FastAPI](https://fastapi.tiangolo.com/es/tutorial/): de cero a una API completa.
- 🗂️ [Aplicaciones más grandes - múltiples archivos](https://fastapi.tiangolo.com/es/tutorial/bigger-applications/): routers y estructura de carpetas.
- 🧩 [Dependencias](https://fastapi.tiangolo.com/es/tutorial/dependencies/) y [dependencias con yield](https://fastapi.tiangolo.com/es/tutorial/dependencies/dependencies-with-yield/).
- ❗ [Manejo de errores](https://fastapi.tiangolo.com/es/tutorial/handling-errors/).
- 📝 [Metadatos y docs](https://fastapi.tiangolo.com/es/tutorial/metadata/) y [respuestas adicionales](https://fastapi.tiangolo.com/es/advanced/additional-responses/).
- 🔄 [Lifespan events](https://fastapi.tiangolo.com/es/advanced/events/) y [settings](https://fastapi.tiangolo.com/es/advanced/settings/).
- 🧪 [Testing](https://fastapi.tiangolo.com/es/tutorial/testing/) y [sobrescribir dependencias](https://fastapi.tiangolo.com/es/advanced/testing-dependencies/).
- ⚡ [Concurrencia y async/await](https://fastapi.tiangolo.com/es/async/).
- 🏗️ [Full Stack FastAPI Template](https://github.com/fastapi/full-stack-fastapi-template): plantilla oficial de un proyecto real.

**Pydantic**

- 📖 [Documentación de Pydantic](https://docs.pydantic.dev/latest/): [modelos](https://docs.pydantic.dev/latest/concepts/models/), [fields](https://docs.pydantic.dev/latest/concepts/fields/) y [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/).

**SQLAlchemy y Alembic**

- 📖 [Documentación de SQLAlchemy 2.0](https://docs.sqlalchemy.org/en/20/) y su [tutorial unificado](https://docs.sqlalchemy.org/en/20/tutorial/index.html).
- 🗃️ [Declarar tablas con Mapped](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html).
- ⏳ [SQLAlchemy con asyncio](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html).
- 🔀 [Tutorial de Alembic](https://alembic.sqlalchemy.org/en/latest/tutorial.html): migraciones.

**Redis y MongoDB**

- 🟥 [redis-py](https://redis.readthedocs.io/en/stable/), sus [ejemplos con asyncio](https://redis.readthedocs.io/en/stable/examples/asyncio_examples.html) y la [guía de redis-py en redis.io](https://redis.io/docs/latest/develop/clients/redis-py/).
- 🍃 [PyMongo (driver oficial de MongoDB)](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/).

**Logs, tests y mappers**

- 🪵 [Loguru](https://loguru.readthedocs.io/en/stable/).
- 🧪 [pytest](https://docs.pytest.org/en/stable/) y [pytest-asyncio](https://pytest-asyncio.readthedocs.io/en/latest/).
- 🔁 [py-automapper](https://github.com/anikolaienko/py-automapper) ([PyPI](https://pypi.org/project/py-automapper/)).

**HTTP**

- 🌐 [Códigos de estado HTTP en MDN](https://developer.mozilla.org/es/docs/Web/HTTP/Reference/Status) (en español).

**Arquitectura (para profundizar)**

- 🧅 [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html), de Robert C. Martin.
- ⬡ [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/), de Alistair Cockburn.
- 🐍 [Architecture Patterns with Python (Cosmic Python)](https://www.cosmicpython.com/book/preface.html): libro gratuito online, el mejor recurso para aplicar todo esto en Python.
- 📚 Martin Fowler: [Domain-Driven Design](https://martinfowler.com/bliki/DomainDrivenDesign.html), [Value Object](https://martinfowler.com/bliki/ValueObject.html), [Repository](https://martinfowler.com/eaaCatalog/repository.html) y [DTO](https://martinfowler.com/eaaCatalog/dataTransferObject.html).

## Para terminar

La arquitectura por capas separa el código según la pregunta que responde:

- **Domain:** qué es válido. Entidades, value objects, enums, reglas y errores de dominio. Python puro, sin I/O.
- **Application:** qué sabe hacer el sistema. Casos de uso que coordinan, interfaces que piden lo que necesitan sin atarse a una tecnología, DTOs, mappers y errores listos para HTTP.
- **Infrastructure:** con qué tecnología. Configuración, modelos, repositorios, cachés y servicios que implementan las interfaces.
- **Presentation:** cómo se habla con el exterior. Schemas, routers, dependencias, documentación y traducción de errores.

Y por encima de todo, la **regla de dependencia**: los imports siempre apuntan hacia el dominio.

Si quieres practicar, coge la agenda de contactos del [ejercicio de OpenAPI y FastAPI]({% post_url 2026-11-11-ejercicio-agenda-openapi-postman-fastapi %}) y reorganízala en estas cuatro capas: una entidad `Contact` que valide su email y su teléfono, un `ContactRepository` como interfaz, una implementación en memoria para los tests y otra con SQLAlchemy, y los routers llamando a casos de uso. Después, levanta PostgreSQL y Redis con [Docker Compose]({% post_url 2026-11-12-docker %}) y comprueba que puedes cambiar la implementación en memoria por la real **tocando solo `dependencies.py`**. Cuando lo consigas, habrás entendido de verdad para qué sirven las capas.
