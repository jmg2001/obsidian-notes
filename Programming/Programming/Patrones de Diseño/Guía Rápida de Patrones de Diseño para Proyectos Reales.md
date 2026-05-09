
---
# ¿Qué son los patrones de diseño?

Son soluciones reutilizables para problemas comunes de arquitectura y diseño de software.

NO son código exacto.

Son formas probadas de organizar la lógica.

---
# Idea importante

## Un patrón NO se usa porque “se ve profesional”.

Se usa porque:

- simplifica mantenimiento
- desacopla código
- facilita escalabilidad
- evita repetir lógica
- hace sistemas extensibles

---
# Cómo pensar los patrones

## Pregúntate:

### 1. ¿Quién crea los objetos?

→ Factory / Builder / Singleton
### 2. ¿Cómo se comunican?

→ Observer
### 3. ¿Cómo cambio comportamientos?

→ Strategy
### 4. ¿Cómo agrego funcionalidades?

→ Decorator
### 5. ¿Cómo organizo responsabilidades?

→ MVC / Repository / Mediator

---
# 1.- Singleton

## Idea Mental

> “Debe existir SOLO UNO.”

---
## Comparación Real

Como el árbitro de fútbol.

No puede haber 4 árbitros principales tomando decisiones distintas.

---

## Qué hace

Garantiza una sola instancia global.

---

## Cuándo usarlo

✅ Configuración global

✅ Logger

✅ Conexión a base de datos

✅ Driver de hardware

✅ Comunicación serial

✅ Cliente MQTT

---

## Casos reales

### PLC Communication Manager

```
plc = PLCConnection.get_instance()
```

Evita múltiples conexiones simultáneas.

---

### Logger central

```
logger.write("Error")
```

---

### Configuración global

```
config.ip
```

---

## Problema que resuelve

Evita:

- conflictos
- múltiples conexiones
- estados inconsistentes

---

## Cuándo NO usarlo

❌ Cuando introduces dependencias globales innecesarias.

❌ Cuando dificulta testing.

---

## Problema común

Abusar del Singleton convierte todo en variables globales disfrazadas.

---

## Ejemplo mental rápido

> “Solo puede existir uno.”

---

---

# 2.- Observer

## Idea Mental

> “Cuando algo cambia, todos los interesados se enteran automáticamente.”

---
## Comparación Real

Grupo de WhatsApp.

Cuando alguien manda mensaje:

- todos reciben notificación
- el emisor no necesita conocer a cada persona

---
## Qué hace

Permite suscribirse a eventos.

---
## Casos reales

### Interfaces gráficas

Botones notifican eventos.

---
### MQTT

Subscribers reaccionan automáticamente.

---
### SCADA

Cuando cambia un tag:

- gráficas actualizan
- alarmas reaccionan
- logs guardan datos

---
### Sistemas de eventos

```
sensor.onChange += actualizarPantalla
```

---
## Problema que resuelve

Evita:

```python
if x:  
	actualizarGrafica()  
	actualizarLog()  
	actualizarUI()  
	actualizarAlarmas()
```

---
## Beneficios

✅ Desacopla componentes

✅ Escalable

✅ Muy flexible

---
## Cuándo NO usarlo

❌ Cuando genera demasiados eventos difíciles de rastrear.

---
## Problema común

“Spaghetti de eventos”.

---
## Ejemplo mental rápido

> “Suscríbete y te aviso.”

---

# 3.- Factory

## Idea Mental

> “No me importa cómo lo construyes, solo dame el objeto listo.”

---
## Comparación Real

Restaurante.

Tú pides:

```
"Hamburguesa"
```

La cocina decide:

- ingredientes
- preparación
- cocción

---
## Qué hace

Centraliza creación de objetos.

---
## Casos reales

### Drivers industriales

```python
driver = DriverFactory.create("modbus")
```

---
### Bases de datos

```python
db = DatabaseFactory.create("sqlite")
```

---
### UI dinámica

```python
control = ControlFactory.create("button")
```

---
## Problema que resuelve

Evita:

```python
if tipo == "modbus":
```

por todo el proyecto.

---
## Beneficios

✅ Código desacoplado

✅ Fácil extender

✅ Fácil cambiar implementaciones

---
## Cuándo NO usarlo

❌ Cuando la creación es extremadamente simple.

---
## Ejemplo mental rápido

> “Pídelo, no lo construyas tú.”

---

# 4.- Strategy

## Idea Mental

> “El comportamiento puede cambiar dinámicamente.”

---
## Comparación Real

Google Maps.

Puede calcular rutas:

- rápida
- corta
- sin peajes

La app sigue siendo la misma.

---
## Qué hace

Permite cambiar algoritmos sin cambiar el código principal.

---
## Casos reales

### Métodos de pago

```python
PagoTarjeta()
PagoPayPal()
PagoTransferencia()
```

---
### Control PID

Diferentes algoritmos:

- PID
- On/Off
- Fuzzy
- MPC

---
### Compresión

```python
ZipStrategy
RarStrategy
```

---
### Comunicación

```python
TCPStrategy
SerialStrategy
MQTTStrategy
```

---
## Problema que resuelve

Evita:

```
if modo == ...
```

gigantes.

---
## Beneficios

✅ Código limpio

✅ Algoritmos intercambiables

✅ Fácil testing

---
## Cuándo NO usarlo

❌ Cuando nunca cambiará el comportamiento.

---
## Ejemplo mental rápido

> “Mismo problema, distintas formas de resolverlo.”

---

# 5.- Decorator

## Idea Mental

> “Agregar funcionalidades encima.”

---
## Comparación Real

Vestirse por capas.

```
Player + Armadura + Escudo + Botas
```

---
## Qué hace

Agrega funcionalidades sin modificar la clase original.

---
## Casos reales

### Logs

```python
ConexionConLogs()
```

---
### Compresión + cifrado

```
Archivo+ ZIP + AES
```

---
### Streams

Muy usado en .NET y Java.

```
FileStream + BufferedStream + CryptoStream
```

---
### UI

```
Botón+ sombra+ borde+ animación
```

---
## Problema que resuelve

Evita herencia gigante.

---
## Beneficios

✅ Flexible

✅ Reutilizable

✅ Modular

---
## Cuándo NO usarlo

❌ Cuando las capas se vuelven imposibles de entender.

---
## Ejemplo mental rápido

> “Le agrego capacidades sin tocar lo original.”

---
# 6.- Builder

## Idea Mental

> “Construir paso a paso.”

---
## Comparación Real

Pedir Subway.

```
Pan + carne + queso + vegetales
```

---
## Qué hace

Construye objetos complejos de forma legible.

---
## Problema clásico

Constructores horribles:

```
Usuario( nombre, edad, telefono, direccion, ciudad, pais, cp, email)
```

---
## Solución

```
usuario = UsuarioBuilder() .setNombre("Carlos") .setEdad(20) .setPais("MX") .build()
```

---
## Casos reales

### Configuración industrial

PLC config.

---
### HTTP Requests

Muy usado en APIs.

---
### Queries SQL

ORMs.

---
### UI compleja

Ventanas configurables.

---
## Beneficios

✅ Legible

✅ Escalable

✅ Evita errores

---
## Cuándo NO usarlo

❌ Para objetos simples.

---
## Ejemplo mental rápido

> “Construcción paso por paso.”

---

# 7.- Adapter

## Idea Mental

> “Traductor entre sistemas incompatibles.”

---
## Comparación Real

Adaptador USB-C → HDMI.

---
## Qué hace

Convierte una interfaz en otra compatible.

---
## Casos reales

### Protocolos industriales

```
Modbus -> MQTT
```

---
### APIs viejas

---
### Hardware legacy

---
### Librerías externas

---
## Beneficios

✅ Reutilización

✅ Compatibilidad

✅ Integración

---
## Ejemplo mental rápido

> “Hace que dos cosas incompatibles puedan hablar.”

---
# 8.- Facade

## Idea Mental

> “Interfaz simple para algo complejo.”

---
## Comparación Real

Botón:

```
"Encender carro"
```

Internamente:

- combustible
- sensores
- ECU
- motor
- batería

---
## Qué hace

Oculta complejidad.

---
## Casos reales

### SDKs industriales

---
### APIs simplificadas

---
### Librerías complejas

---
## Beneficios

✅ Código simple

✅ Fácil usar

✅ Reduce dependencias

---
## Ejemplo mental rápido

> “Te doy una sola puerta de entrada.”

---
# 9.- Repository

## Idea Mental

> “Intermediario entre aplicación y datos.”

---
## Qué hace

Oculta acceso a base de datos.

---
## Casos reales

### Entity Framework

---
### SQLite

---
### PI System

---
### InfluxDB

---
## Beneficios

✅ Cambiar DB fácilmente

✅ Testing simple

✅ Código limpio

---
## Ejemplo mental rápido

> “No hables directamente con la base de datos.”

---
# 10.- MVC (Model View Controller)

## Idea Mental

Separar:

- datos
- interfaz
- lógica

---
## Casos reales

### Web

ASP.NET MVC.

---
### WinForms grandes

---
### React + API

---
## Estructura

|Parte|Responsabilidad|
|---|---|
|Model|Datos|
|View|Interfaz|
|Controller|Lógica|

---
## Beneficios

✅ Orden

✅ Escalabilidad

✅ Mantenimiento

---
## Problema que resuelve

Evita mezclar:

```
SQL + UI + lógica
```

todo junto.

---
## Ejemplo mental rápido

> “Cada cosa tiene su responsabilidad.”

---
# 11.- Mediator

## Idea Mental

> “Nadie se comunica directamente.”

---
## Comparación Real

Torre de control aérea.

---
## Qué hace

Centraliza comunicación.

---
## Casos reales

### Sistemas grandes

---
### UI complejas

---
### Eventos industriales

---
## Beneficios

✅ Menos acoplamiento

✅ Más control

---
## Ejemplo mental rápido

> “Todos hablan mediante un intermediario.”

---


# Tabla Mental Súper Rápida

|Patrón|Úsalo cuando...|
|---|---|
|Singleton|Solo debe existir uno|
|Observer|Necesitas eventos/notificaciones|
|Factory|Quieres abstraer creación|
|Strategy|El algoritmo cambia|
|Decorator|Agregas funcionalidades dinámicamente|
|Builder|El objeto es complejo|
|Adapter|Sistemas incompatibles|
|Facade|Quieres simplificar|
|Repository|Separar acceso a datos|
|MVC|Separar responsabilidades|
|Mediator|Centralizar comunicación|

---
# Patrones MUY usados en proyectos industriales

|Área|Patrones comunes|
|---|---|
|SCADA|Observer + Singleton|
|PLC Drivers|Factory + Strategy|
|MQTT|Observer|
|UI|MVC + Observer|
|Bases de datos|Repository|
|Protocolos|Adapter|
|Logging|Singleton + Decorator|
|APIs|Facade|
|Control industrial|Strategy|

---
# Regla práctica REAL

## NO uses patrones porque sí.

Muchos proyectos malos tienen:

- demasiados patrones
- sobrearquitectura
- complejidad innecesaria

---
# Pregunta clave

## “¿Qué problema REAL estoy resolviendo?”

Si no puedes responder eso:  
NO necesitas el patrón.

---
# Consejo importante

Los mejores sistemas normalmente usan:

- pocos patrones
- bien aplicados
- en lugares correctos

---
# Combinaciones reales muy comunes

## Backend industrial

```
Factory -> crear driversSingleton -> conexión centralObserver -> eventosRepository -> datosStrategy -> protocolos
```

---
## UI moderna

```
MVC + Observer + Mediator
```

---
## Sistema IoT

```
Singleton MQTT + Observer eventos + Strategy protocolos + Repository históricos
```