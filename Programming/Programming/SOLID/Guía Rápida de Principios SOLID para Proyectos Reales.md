
---
# ¿Qué es SOLID?

Son 5 principios para escribir software:

- mantenible
- escalable
- desacoplado
- fácil de extender
- fácil de testear

---
# Idea importante

SOLID NO es:

```
"Hacer muchas clases"
```

SOLID es:

```
"Reducir dependencia y complejidad"
```

---
# Problema real que SOLID intenta evitar

Código que después de unos meses se vuelve:

- imposible de modificar
- lleno de IFs
- acoplado
- difícil de probar
- frágil
- imposible de reutilizar

---
# Los 5 principios

|Letra|Nombre|
|---|---|
|S|Single Responsibility|
|O|Open/Closed|
|L|Liskov Substitution|
|I|Interface Segregation|
|D|Dependency Inversion|

---

# 1.- S — Single Responsibility Principle (SRP)

## Principio de Responsabilidad Única

---
## Idea Mental

> “Una clase debe tener UNA sola razón para cambiar.”

---
## Comparación Real

Un mesero:

- toma órdenes
- entrega comida

Pero NO:

- cocina
- administra inventario
- hace contabilidad

---
## Problema típico

Clase gigante:

``` python
class Usuario:    
	guardar_db()    
	enviar_email()    
	validar_password()    
	generar_reporte()
```

---
## Problema

La clase tiene demasiadas responsabilidades.

Si cambia:

- la DB
- el email
- la validación

la clase cambia.

---
## Solución

Separar responsabilidades.

```
Usuario
UsuarioRepository
EmailService
PasswordValidator
```

---
## Casos reales

## SCADA

❌ Clase hace:

- UI
- lectura PLC
- logs
- alarmas

✅ Separar:

- PLCService
- AlarmManager
- Logger
- UIController

---
## APIs

Separar:

- controlador
- lógica negocio
- acceso datos

---
## Beneficios

✅ Código limpio

✅ Más mantenible

✅ Fácil testing

✅ Menos acoplamiento

---
## Señal de alerta

Si una clase:

- hace demasiadas cosas
- tiene métodos sin relación
- cambia por múltiples motivos

→ viola SRP.

---
## Ejemplo mental rápido

> “Una clase = un trabajo.”

---

# 2.- O — Open/Closed Principle (OCP)

# Principio Abierto/Cerrado

---
## Idea Mental

> “Abierto para extender, cerrado para modificar.”

---
## Comparación Real

Un cargador USB.

Puedes conectar nuevos dispositivos SIN modificar el cargador.

---
# Problema típico

```
if tipo == "paypal":elif tipo == "tarjeta":elif tipo == "crypto":
```

Cada nuevo método obliga modificar código existente.

---
# Problema

Cada modificación:

- rompe cosas
- introduce bugs
- aumenta riesgo

---
# Solución

Extender mediante abstracciones.

```
class MetodoPago:    
	pagar()
	
class PayPal(MetodoPago)

class Tarjeta(MetodoPago)
```

---
# Casos reales

## Drivers industriales

Agregar nuevo protocolo:

- Modbus
- OPC UA
- MQTT

SIN tocar lógica principal.

---
## Sistemas de reportes

Agregar formatos:

- PDF
- Excel
- CSV

sin modificar el motor.

---
# Beneficios

✅ Escalable

✅ Menos riesgo

✅ Fácil extender

---
# Señal de alerta

Cada nueva funcionalidad requiere:

```
editar código viejo
```

---
# Ejemplo mental rápido

> “Agregar, no romper.”


---

# 3.- L — Liskov Substitution Principle (LSP)

# Principio de Sustitución de Liskov

---

## Idea Mental

> “Una clase hija debe poder reemplazar a la padre sin romper el sistema.”

---

## Comparación Real

Si rentas un auto:

```
Auto = clase base
```

esperas:

- acelerar
- frenar
- girar

Si te entregan un “auto” que no gira:  
rompe expectativas.

---

# Problema clásico

```
class Ave:    volar()class Pinguino(Ave):
```

❌ El pingüino NO vuela.

---

# Problema

La herencia es incorrecta.

---

# Solución

Crear abstracciones correctas.

```
class Aveclass AveVoladora(Ave)
```

---

# Casos reales

## Drivers

Si:

```
driver.connect()
```

todos los drivers deben comportarse correctamente.

---

## Bases de datos

SQLite y PostgreSQL deben respetar el mismo contrato.

---

# Beneficios

✅ Polimorfismo real

✅ Menos bugs

✅ Arquitectura coherente

---

# Señal de alerta

La clase hija:

- rompe comportamientos
- lanza excepciones inesperadas
- ignora funciones base

---

# Ejemplo mental rápido

> “Si parece igual, debe comportarse igual.”

---

---

# 4.- I — Interface Segregation Principle (ISP)

# Principio de Segregación de Interfaces

---

## Idea Mental

> “No obligues a implementar cosas que no se usan.”

---

## Comparación Real

Un control remoto gigante con:

- 100 botones
- usas 5

---

# Problema típico

```
class IWorker:    trabajar()    comer()    dormir()
```

Robot:

```
class Robot(IWorker)
```

❌ El robot NO come.

---

# Problema

Interfaces demasiado grandes.

---

# Solución

Interfaces pequeñas.

```
class ITrabajadorclass IComedor
```

---

# Casos reales

## Drivers industriales

No todos soportan:

- escritura
- lectura
- alarmas
- históricos

---

## APIs

Separar:

- lectura
- escritura
- administración

---

# Beneficios

✅ Menos acoplamiento

✅ Más flexibilidad

✅ Interfaces limpias

---

# Señal de alerta

Implementas métodos así:

```
raise NotImplementedError()
```

---

# Ejemplo mental rápido

> “No obligues a otros a cargar funciones inútiles.”

---

---

# 5.- D — Dependency Inversion Principle (DIP)

# Principio de Inversión de Dependencias

---

## Idea Mental

> “Depende de abstracciones, no de implementaciones.”

---

## Comparación Real

Un enchufe universal.

Tu TV no depende:

```
"CFE específicamente"
```

solo depende de:

```
"energía eléctrica"
```

---

# Problema típico

```
class Reporte:    db = MySQLDatabase()
```

La clase depende directamente de MySQL.

---

# Problema

Si cambias:

- SQLite
- PostgreSQL
- InfluxDB

rompes código.

---

# Solución

Depender de interfaces.

```
class IDatabaseclass MySQLDatabase(IDatabase)class SQLiteDatabase(IDatabase)
```

---

# Casos reales

## SCADA

UI depende de:

```
IDataSource
```

NO de Modbus directo.

---

## Logging

```
ILogger
```

Puede ser:

- archivo
- consola
- nube

---

## Repositorios

Muy usado en .NET.

---

# Beneficios

✅ Testing fácil

✅ Bajo acoplamiento

✅ Reemplazo sencillo

✅ Escalabilidad

---

# Señal de alerta

Tu clase hace:

```
new MySQL()
```

por todas partes.

---

# Ejemplo mental rápido

> “No dependas del hardware exacto.”

---

---

# Cómo se relacionan entre sí

|Principio|Qué combate|
|---|---|
|SRP|Clases gigantes|
|OCP|IFs infinitos|
|LSP|Herencias incorrectas|
|ISP|Interfaces monstruosas|
|DIP|Acoplamiento fuerte|

---

# Ejemplo REAL industrial

## ❌ Sistema mal diseñado

```
PantallaWinForms ├── SQL ├── Modbus ├── Logs ├── Alarmas ├── MQTT ├── Reportes └── Excel
```

Todo mezclado.

---

# ✅ Sistema usando SOLID

```
UI ├── IDataService ├── ILogger ├── IAlarmService └── IMessageBroker
```

Implementaciones separadas:

```
ModbusServiceMQTTServiceInfluxRepositoryFileLogger
```

---

# Beneficios REALES en proyectos

## Con SOLID puedes:

✅ cambiar DB rápido

✅ agregar protocolos

✅ cambiar hardware

✅ hacer testing

✅ reutilizar código

✅ escalar sistemas

✅ trabajar en equipo

---

# Problema REAL

Muchos proyectos industriales empiezan así:

```
"solo será algo pequeño"
```

6 meses después:

```
40,000 líneas
```

y sin SOLID se vuelven inmantenibles.

---

# Señales de código malo

## Si ves esto constantemente:

### Clases enormes

```
3000+ líneas
```

---

### IFs gigantes

```
if protocolo == ...
```

---

### Dependencias directas

```
new SqlConnection()
```

---

### Métodos vacíos

```
pass
```

---

### Cambiar algo rompe todo

→ probablemente falta SOLID.

---

# Importante

## SOLID NO significa:

- demasiadas interfaces
- arquitectura exagerada
- crear 500 clases

---

# Error MUY común

Sobreingeniería.

---

# Regla práctica REAL

## Antes de aplicar SOLID pregúntate:

### ¿Este sistema realmente crecerá?

Porque:

- un script pequeño NO necesita arquitectura enterprise
- una plataforma SCADA sí

---

# Dónde SOLID es MÁS importante

|Tipo sistema|Importancia|
|---|---|
|SCADA|Muy alta|
|Backend APIs|Muy alta|
|ERP|Muy alta|
|Drivers industriales|Muy alta|
|Sistemas embebidos pequeños|Media|
|Scripts rápidos|Baja|

---

# Relación con Patrones de Diseño

SOLID y patrones trabajan juntos.

---

# Ejemplos comunes

|Principio|Patrón relacionado|
|---|---|
|OCP|Strategy|
|DIP|Repository|
|SRP|MVC|
|OCP|Factory|
|DIP|Adapter|
|ISP|Facade|

---

# Tabla Mental Súper Rápida

|Principio|Piensa así|
|---|---|
|SRP|Una clase = una responsabilidad|
|OCP|Extiende sin modificar|
|LSP|Las hijas deben comportarse bien|
|ISP|Interfaces pequeñas|
|DIP|Depende de abstracciones|

---

# Regla final IMPORTANTÍSIMA

## SOLID NO busca:

```
"código elegante"
```

Busca:

```
"código que sobreviva al tiempo"
```

Porque el verdadero problema del software NO es escribirlo.

Es mantenerlo durante años.