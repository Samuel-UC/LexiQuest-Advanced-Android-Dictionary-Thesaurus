# 📖 LexiQuest: Diccionario y Tesauro Avanzado para Android

[![Plataforma: Android](https://img.shields.io/badge/Plataforma-Android-green.svg)](https://developer.android.com/)
[![Lenguaje: Kotlin](https://img.shields.io/badge/Lenguaje-Kotlin-purple.svg)](https://kotlinlang.org/)
[![API: Dictionary API](https://img.shields.io/badge/Datos-Lexical_API-orange.svg)](https://dictionaryapi.dev/)
[![Arquitectura: MVVM](https://img.shields.io/badge/Arquitectura-MVVM-red.svg)](https://developer.android.com/topic/libraries/architecture/viewmodel)
[![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Descripción General
**LexiQuest** es una aplicación de Android de nivel profesional diseñada para la referencia lingüística rápida. Construida con **Kotlin**, esta herramienta sirve como un léxico digital completo, proporcionando a los usuarios acceso instantáneo a definiciones de palabras, sinónimos y antónimos.

La aplicación utiliza redes asíncronas para obtener datos de bases de datos léxicas de alta autoridad, garantizando que los usuarios reciban información precisa y actualizada. Con un enfoque en **Material Design 3**, LexiQuest ofrece una interfaz de usuario refinada que prioriza la legibilidad y la facilidad de navegación.

---

## 🚀 Características Clave
* **Motor de Búsqueda Global:** Recuperación instantánea de definiciones desde una API léxica de múltiples fuentes.
* **Tesauro Integrado:** Visualización de sinónimos y antónimos para cualquier término buscado para expandir el vocabulario.
* **Retroalimentación de UI Inteligente:** Visualización dinámica de transcripciones fonéticas y categorías gramaticales (Sustantivos, Verbos, Adjetivos).
* **Redes Asíncronas:** Utiliza librerías modernas para asegurar que la interfaz de usuario permanezca fluida durante la obtención de datos.
* **Historial de Búsqueda:** Caché local optimizada para volver a visitar rápidamente palabras buscadas anteriormente.

---

## 🛠️ Aspectos Técnicos Destacados

### 1. Integración de API y Parseo JSON
El núcleo de la aplicación gestiona respuestas JSON complejas de servicios RESTful, mapeándolas a Data Classes de Kotlin estructuradas para un renderizado eficiente en la interfaz de usuario.

```kotlin
// Ejemplo del Modelo de Datos para el mapeo léxico
data class WordDefinition(
    val word: String,
    val meanings: List<Meaning>,
    val phonetics: List<Phonetic>
)

// Lógica para obtener datos de forma asíncrona
fun fetchWordData(query: String) {
    viewModelScope.launch {
        val response = repository.getDefinition(query)
        if (response.isSuccessful) {
            _wordData.postValue(response.body())
        }
    }
}

```

### 2. Componentes de UI Reactivos

Los resultados de búsqueda se muestran mediante un enfoque reactivo, asegurando que cada vez que el modelo de datos se actualiza, la Vista refleje los cambios inmediatamente sin necesidad de refrescos manuales.

```kotlin
// Implementación del patrón Observer
viewModel.wordData.observe(viewLifecycleOwner) { data ->
    binding.apply {
        textViewDefinition.text = data.meanings[0].definitions[0].definition
        textViewSynonyms.text = data.meanings[0].synonyms.joinToString(", ")
    }
}

```

### 3. Capa de Red Optimizada

Implementación de interceptores y manejo de errores para gestionar problemas de conectividad, asegurando que la aplicación maneje escenarios de "Sin Internet" o "Palabra No Encontrada" de manera elegante.

---

## 📂 Estructura del Proyecto

```text
LexiQuest/
├── app/
│   ├── src/main/
│   │   ├── java/com/lexiquest/
│   │   │   ├── api/            # Interfaces de Retrofit y Config de API
│   │   │   ├── model/          # Clases de datos y Mapeo JSON
│   │   │   ├── repository/     # Gestión de fuentes de datos
│   │   │   └── ui/             # ViewModels y lógica de Fragments
│   │   └── res/layout/         # Definiciones XML de la interfaz
├── build.gradle                # Gestión de dependencias
└── README.md                   # Documentación

```

---

## 🔧 Instalación y Configuración

1. **Clonar el repositorio:**
```bash
git clone [https://github.com/tu-usuario/LexiQuest.git](https://github.com/tu-usuario/LexiQuest.git)

```


2. **Abrir en Android Studio:**
Carga el proyecto y espera a que la sincronización de Gradle finalice.
3. **Configuración de API:**
Asegúrate de que el dispositivo/emulador tenga acceso a internet para conectar con los servidores léxicos.
4. **Ejecutar:**
Presiona `Shift + F10` o haz clic en el botón **Run** para desplegar en tu dispositivo.

---

## 🎮 Guía de la Interfaz

| Componente | Funcionalidad |
| --- | --- |
| **Barra de Búsqueda** | Punto de entrada para consultar la base de datos léxica. |
| **Tarjeta de Significados** | Muestra definiciones y ejemplos de uso. |
| **Sección de Tesauro** | Lista de sinónimos relacionados y antónimos opuestos. |
| **Icono de Audio** | (Opcional/Escalable) Reproducción de pronunciación fonética. |

---

## 📈 Objetivos de Aprendizaje

Este proyecto demuestra competencia en:

* **Consumo de API REST:** Manejo de solicitudes y respuestas HTTP (GET/POST).
* **Kotlin Coroutines:** Gestión de hilos en segundo plano para redes de alto rendimiento.
* **Patrones de UI Modernos:** Implementación de RecyclerViews y CardViews para datos estructurados.
* **Gestión de Estado:** Uso de LiveData para crear una aplicación robusta y consciente del ciclo de vida.

---

## 📄 Licencia

Este proyecto está bajo la **Licencia MIT**.

**Desarrollado por Samuel Upegui Cardona.**
*"Potenciando la comunicación a través de la precisión técnica."*

```
