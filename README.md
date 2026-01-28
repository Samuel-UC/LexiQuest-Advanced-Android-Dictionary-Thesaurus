# 📖 LexiQuest: Advanced Android Dictionary & Thesaurus

[![Platform: Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com/)
[![Language: Kotlin](https://img.shields.io/badge/Language-Kotlin-purple.svg)](https://kotlinlang.org/)
[![API: Dictionary API](https://img.shields.io/badge/Data-Lexical_API-orange.svg)](https://dictionaryapi.dev/)
[![Architecture: MVVM](https://img.shields.io/badge/Architecture-MVVM-red.svg)](https://developer.android.com/topic/libraries/architecture/viewmodel)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Overview
**LexiQuest** is a professional-grade Android application designed for rapid linguistic reference. Built with **Kotlin**, this tool serves as a comprehensive digital lexicon, providing users with instant access to word definitions, synonyms, and antonyms. 

The application utilizes asynchronous networking to fetch data from high-authority lexical databases, ensuring that users receive accurate and up-to-date information. With a focus on **Material Design 3**, LexiQuest offers a refined user interface that prioritizes readability and ease of navigation.

---

## 🚀 Key Features
* **Global Search Engine:** Instant retrieval of definitions from a multi-source lexical API.
* **Integrated Thesaurus:** View synonyms and antonyms for any searched term to expand vocabulary.
* **Smart UI Feedback:** Dynamic display of phonetic transcriptions and part-of-speech categories (Nouns, Verbs, Adjectives).
* **Asynchronous Networking:** Utilizes modern libraries to ensure the UI remains responsive during data fetching.
* **Search History:** Optimized local caching to revisit previously searched words quickly.

---

## 🛠️ Technical Highlights

### 1. API Integration & JSON Parsing
The core of the application handles complex JSON responses from RESTful services, mapping them to structured Kotlin Data Classes for efficient UI rendering.

```kotlin
// Example of the Data Model for Lexical mapping
data class WordDefinition(
    val word: String,
    val meanings: List<Meaning>,
    val phonetics: List<Phonetic>
)

// Logic for fetching data asynchronously
fun fetchWordData(query: String) {
    viewModelScope.launch {
        val response = repository.getDefinition(query)
        if (response.isSuccessful) {
            _wordData.postValue(response.body())
        }
    }
}

```

### 2. Reactive UI Components

The search results are displayed using a reactive approach, ensuring that whenever the data model updates, the View reflects the changes immediately without manual refreshes.

```kotlin
// Observer pattern implementation
viewModel.wordData.observe(viewLifecycleOwner) { data ->
    binding.apply {
        textViewDefinition.text = data.meanings[0].definitions[0].definition
        textViewSynonyms.text = data.meanings[0].synonyms.joinToString(", ")
    }
}

```

### 3. Optimized Network Layer

Implementation of interceptors and error handling to manage connectivity issues, ensuring the app handles "No Internet" or "Word Not Found" scenarios gracefully.

---

## 📂 Project Structure

```text
LexiQuest/
├── app/
│   ├── src/main/
│   │   ├── java/com/lexiquest/
│   │   │   ├── api/            # Retrofit interfaces & API Config
│   │   │   ├── model/          # Data classes & JSON Mapping
│   │   │   ├── repository/     # Data source management
│   │   │   └── ui/             # ViewModels & Fragment logic
│   │   └── res/layout/         # UI XML definitions
├── build.gradle                # Dependency management
└── README.md                   # Documentation

```

---

## 🔧 Installation & Setup

1. **Clone the repository:**
```bash
git clone [https://github.com/your-username/LexiQuest.git](https://github.com/your-username/LexiQuest.git)

```


2. **Open in Android Studio:**
Load the project and wait for the Gradle sync to complete.
3. **API Configuration:**
Ensure the device/emulator has internet access to reach the lexical servers.
4. **Run:**
Press `Shift + F10` or click the **Run** button to deploy to your device.

---

## 🎮 Interface Guide

| Component | Functionality |
| --- | --- |
| **Search Bar** | Entry point for querying the lexical database. |
| **Meanings Card** | Displays definitions and examples of use. |
| **Thesaurus Section** | List of related synonyms and opposite antonyms. |
| **Audio Icon** | (Optional/Scalable) Play phonetic pronunciation. |

---

## 📈 Learning Objectives

This project demonstrates proficiency in:

* **REST API Consumption:** Handling HTTP requests and responses (GET/POST).
* **Kotlin Coroutines:** Managing background threads for high-performance networking.
* **Modern UI Patterns:** Implementing RecyclerVews and CardViews for structured data.
* **State Management:** Using LiveData to create a robust, lifecycle-aware application.

---

## 📄 License

This project is licensed under the **MIT License**.

**Developed by Samuel Upegui Cardona.**
*"Empowering communication through technical precision."*

