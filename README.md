# API-Testing-Currency-Converter-QA
Automated and manual QA tests for API-based currency conversion system (Java + ExchangeRate-API).
## 📌 Descripción

Este proyecto contiene pruebas automatizadas que verifican:

- Conversión entre distintas monedas
- Respuestas válidas de la API
- Manejo de errores (como API Key inválida o ausente)

Las pruebas están diseñadas para ejecutarse desde consola y validar resultados básicos mediante condiciones simples.

---

## 🧪 Casos de prueba implementados

### ✅ 1. Conversión USD → ARS
- Verifica que la conversión retorne un valor mayor a 0  
- Valida que la API esté respondiendo correctamente  

### ✅ 2. Conversión USD → EUR
- Comprueba una conversión válida entre monedas internacionales  
- Evalúa consistencia de resultados  

### ✅ 3. Manejo de error (API Key nula o inválida)
- Simula fallo eliminando la API Key  
- Verifica que el sistema controle correctamente la excepción  

---

## 🛠️ Tecnologías utilizadas

- Java
- Consumo de APIs REST
- ExchangeRate API

## ▶️ Ejecución

### 1. Configurar API Key

Configura tu API KEY como variable de entorno:

```bash
export API_KEY=tu_api_key   # Linux / Mac
setx API_KEY "tu_api_key"   # Windows

```bash
export API_KEY=tu_api_key   # Linux / Mac
setx API_KEY "tu_api_key"   # Windows
```
---

### 2. Compilar el proyecto

```bash
javac com/conversor/*.java
```
3. Ejecutar las pruebas
```bash
java com.conversor.TestsConversor
```
---

## 🧪 Tipo de ejecución
### 1. Tests automatizados básicos desde consola
### 2. Validación mediante condiciones (if/else)
### 3. Simulación de errores de API
 Testing manual + automatizado

