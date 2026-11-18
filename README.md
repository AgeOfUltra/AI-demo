# AI Demo

A comprehensive Spring Boot AI demonstration application showcasing various artificial intelligence capabilities powered by **Google Gemini** models and **Spring AI**.

## 📋 Overview

This project demonstrates a wide range of AI-powered features including natural language chat, streaming responses, image generation and analysis, speech-to-text, text-to-speech, Retrieval-Augmented Generation (RAG), vector embeddings, prompt templates, AI agent tools, and content moderation — all built with Spring AI and Google's Gemini models.

## 🚀 Features

### Text Generation
- **Ask Anything** — General-purpose Q&A chat interface powered by Gemini.
- **Streaming Chat** — Real-time streaming responses using Reactor `Flux`.

### Prompt Templates
- **Travel Guide** — Personalized travel recommendations based on city, month, language, and budget.
- **Cuisine Helper** — Discover traditional cuisines from any country with structured JSON responses.
- **Interview Helper** — Tailored interview preparation tips based on company, job title, strengths, and weaknesses.

### Image Processing
- **Image Generation** — Generate images from text prompts using a custom image generation API.
- **Image Analyzer** — Analyze and describe uploaded images using Gemini's vision capabilities.
- **Diet Helper** — Upload food images and receive personalized diet advice.

### Speech
- **Speech-to-Text** — Transcribe audio files to text using Gemini transcription.
- **Text-to-Speech** — Convert text to natural-sounding speech using Gemini TTS (voice: Kore).

### RAG (Retrieval-Augmented Generation)
- **Product Data Bot** — Query a product knowledge base stored in Pinecone vector store for intelligent, context-aware answers.

### Vector Embeddings
- **Embedding Demo** — Generate vector embeddings for text using Gemini embedding models.
- **Job Search Helper** — Search job listings by semantic similarity using vector store.
- **Similarity Finder** — Compute cosine similarity between two text inputs.

### AI Agents & Tools
- **Weather Agent** — AI agent that can call weather tools to fetch real-time weather data.

### Content Safety
- **Moderation** — Analyze text content for potential violations across multiple categories (hate, harassment, violence, self-harm, etc.) with scored results.

## 🛠 Tech Stack

| Component | Technology |
|-----------|-----------|
| Framework | Spring Boot 4.1.1 |
| AI Framework | Spring AI 2.0.1 |
| Language | Java 17 |
| Build Tool | Gradle |
| Chat Model | Gemini 3.5 Flash Lite |
| Embedding Model | Gemini Embedding 2IM |
| TTS Model | Gemini 3.8 Flash TTS |
| Transcription | Gemini 3.5 Transcribe |
| Vector Store | Pinecone |
| Templating | Thymeleaf |
| Web | Spring WebMVC |
| Reactive | Reactor (for streaming) |

## 📁 Project Structure

```
src/main/java/com/sri/ai/aidemo/
├── config/                  # AI model configurations
│   ├── Config.java
│   ├── CustomeImageModel.java
│   ├── GemenaiTranscriptionModel.java
│   ├── GeminiTextToSpeechModel.java
│   └── VectorInitializer.java
├── embeddings/              # Vector embedding demos
│   ├── EmbeddingDemo.java
│   ├── JobSearchHelper.java
│   └── SimilarityFinder.java
├── imageprocessing/         # Image-related features
│   ├── DietHelperController.java
│   ├── ImageAnalyzerController.java
│   └── ImageGenerationController.java
├── moderations/             # Content moderation
│   └── ModerationController.java
├── rag/                     # RAG-based product bot
│   └── ProductDataBot.java
├── records/                 # Data records
│   └── GeminiModerationResult.java
├── services/                # AI service layer
│   ├── AIService.java
│   ├── GoogleAiService.java
│   └── OpenAiService.java
├── speech/                  # Speech features
│   ├── SpeechToTextController.java
│   └── TextToSpeechController.java
├── text/                    # Text generation features
│   ├── AnswerAnyThingController.java
│   ├── AnswerAnyThingStreamingController.java
│   ├── prompttemplate/      # Prompt template demos
│   │   ├── CuisineHelperController.java
│   │   ├── InterviewHelperController.java
│   │   ├── TravelGuideController.java
│   │   └── dto/
│   └── tools/               # AI agent tools
│       ├── WeatherAgentController.java
│       └── WeatherTools.java
└── util/                    # Utilities
    └── ReasoningStrippingChatMemory.java
```

## ⚙️ Prerequisites

- **Java 17** or higher
- **Gradle 9** (or use the included Gradle wrapper)
- **Google AI API Key** — Get one from [Google AI Studio](https://aistudio.google.com/)
- **Pinecone API Key** — Get one from [Pinecone](https://www.pinecone.io/)
- **Image Generation API Key** — For the custom image generation service

## 🏗 Setup & Configuration

### 1. Clone the Repository

```bash
git clone <repository-url>
cd AI-demo
```

### 2. Configure Environment Variables

Create a `.env` file in the project root with the following variables:

```properties
GOOGLEAI_API_KEY=your_google_ai_api_key_here
PINE_CONE_API_KEY=your_pinecone_api_key_here
OWN_IMAGE_GENERATE_API_KEY=your_image_generation_api_key_here
```

The application will automatically load these from the `.env` file via Spring's config import mechanism.

### 3. Build the Project

```bash
./gradlew clean build -x test
```

### 4. Run the Application

```bash
./gradlew bootRun
```

The application will start on **http://localhost:8081**.

## 🐳 Docker Deployment

### Build the Image

```bash
docker build -t ai-demo .
```

### Run the Container

```bash
docker run -p 8081:8080 \
  -e GOOGLEAI_API_KEY=your_google_ai_api_key \
  -e PINE_CONE_API_KEY=your_pinecone_api_key \
  -e OWN_IMAGE_GENERATE_API_KEY=your_image_api_key \
  ai-demo
```

> **Note:** The Dockerfile exposes port `8080`, but the application is configured to run on port `8081`. Adjust the port mapping accordingly.

## 🌐 Application Endpoints

| Feature | URL |
|---------|-----|
| Home | `http://localhost:8081/` |
| Ask Anything | `http://localhost:8081/showAskAnything` |
| Streaming Chat | `http://localhost:8081/stream` |
| Travel Guide | `http://localhost:8081/showTravelGuide` |
| Cuisine Helper | `http://localhost:8081/showCuisineHelper` |
| Interview Helper | `http://localhost:8081/showInterviewHelper` |
| Image Generator | `http://localhost:8081/showImageGenerator` |
| Image Analyzer | `http://localhost:8081/showImageAnalyzer` |
| Diet Helper | `http://localhost:8081/showDietHelper` |
| Speech-to-Text | `http://localhost:8081/showSpeechToText` |
| Text-to-Speech | `http://localhost:8081/showTextToSpeech` |
| Product Data Bot (RAG) | `http://localhost:8081/showProductDataBot` |
| Embedding Demo | `http://localhost:8081/showEmbedDemo` |
| Job Search Helper | `http://localhost:8081/showJobSearchHelper` |
| Similarity Finder | `http://localhost:8081/showSimilarityFinder` |
| Weather Agent | `http://localhost:8081/showWeatherAgent` |
| Moderation | `http://localhost:8081/showModeration` |

## 📌 Key Configuration Details

- **Chat Model:** `gemini-3.5-flash-lite`
- **Embedding Model:** `gemini-embedding-2im`
- **TTS Model:** `gemini-3.8-flash-tts` (Voice: Kore)
- **Transcription Model:** `gemini-3.5-transcribe`
- **Pinecone Index:** `springaidemo-01`
- **Server Port:** `8081`
- **Max File Upload Size:** `10MB`

## 📄 License

This project is a demonstration application.

## 👨‍💻 Author

Built with ❤️ using Spring AI and Google Gemini.
