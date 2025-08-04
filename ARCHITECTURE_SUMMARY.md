# JIRA Analyzer Web Application - Architecture Summary

## Overview
A comprehensive Django-based web application that combines NLP analysis, interactive dashboards, and AI-powered chat functionality for JIRA ticket analysis and team survey insights.

## 🏗️ Architecture Layers

### 1. Frontend Layer
- **Web Interface**: Bootstrap-based responsive UI
- **Dashboard Pages**: Interactive data visualization pages
- **Chart.js Visualizations**: Real-time charts and graphs
- **AI Chat Interface**: Real-time chat with AI agent
- **File Upload Forms**: Drag-and-drop file upload interface

### 2. API Layer
- **REST Endpoints**: RESTful API for all operations
- **File Upload API** (`/api/upload/`): Handles JIRA and survey file uploads
- **Chat API** (`/api/chat/`): Real-time AI chat functionality
- **RAG API** (`/api/rag/`): Vector search and knowledge base operations
- **Export API** (`/api/export/`): PDF and data export functionality

### 3. Business Logic Layer
- **Django Views** (`analyzer/views.py`): Request handling and response generation
- **Service Layer**: Encapsulated business logic
- **Core Services**:
  - `ChatbotService`: AI chat orchestration
  - `RAGService`: Vector storage and retrieval
  - `DocumentProcessorManager`: Data processing for indexing
  - `RAGQueryProcessor`: Query classification and context building

### 4. NLP Pipeline
- **FinBERT Sentiment Analysis**: Financial domain sentiment using `ProsusAI/finbert`
- **Theme Extraction**: TF-IDF and keyword analysis
- **Text Processing**: BeautifulSoup, regex, and WordNet lemmatization
- **KPI Calculation**: Risk exposure scores and metrics computation

### 5. AI Integration Layer
- **Ollama Llama 3**: Local LLM for response generation
- **LangChain Framework**: AI workflow orchestration
- **Sentence Transformers**: Vector embeddings (`all-MiniLM-L6-v2`)
- **Fallback AI Service**: Backup AI when Ollama unavailable

### 6. Vector Storage
- **ChromaDB**: Vector database for semantic search
- **Vector Embeddings**: Document representations for similarity search
- **Metadata Filtering**: Source attribution and context filtering

### 7. Data Layer
- **Django ORM**: Database abstraction and query optimization
- **Database Models**:
  - `JiraFile`: Uploaded JIRA files metadata
  - `AnalysisResult`: NLP analysis results and metrics
  - `SurveyFile`: Team survey files metadata
  - `SurveyAnalysis`: Survey analysis and KPIs
  - `ClientNote`: User-generated qualitative notes
  - `ChatSession`: AI chat session management
  - `ChatMessage`: Individual chat messages and responses

### 8. File Storage
- **Media Files**: Uploaded files storage
- **JIRA Files**: Excel/CSV ticket exports
- **Survey Files**: Team satisfaction surveys
- **PDF Exports**: Generated analysis reports

### 9. External Systems
- **Celery Tasks**: Asynchronous processing (optional)
- **Redis Cache**: Session and task management
- **SQLite Database**: Development database

## 🔄 Workflow Overview

### File Upload & Processing
1. **Upload**: User uploads JIRA/survey files via `/api/upload/`
2. **Storage**: Files saved to `media/` directory
3. **Model Creation**: `JiraFile` or `SurveyFile` record created
4. **Processing**: Pandas/Openpyxl parsing and NLP analysis
5. **Results**: Data saved in `AnalysisResult` or `SurveyAnalysis`

### NLP Analysis Pipeline
1. **Text Cleaning**: BeautifulSoup and regex preprocessing
2. **Sentiment Analysis**: FinBERT financial sentiment scoring
3. **Theme Extraction**: TF-IDF and keyword analysis
4. **KPI Computation**: Risk exposure and performance metrics
5. **Insights Generation**: Actionable business insights

### Dashboard Rendering
1. **Data Queries**: Django ORM aggregations and filtering
2. **JSON Serialization**: Template context preparation
3. **Chart Rendering**: Chart.js interactive visualizations
4. **Real-time Updates**: Dynamic data refresh

### RAG Integration (Auto-indexing)
1. **Signal Triggers**: Django signals on data creation/update
2. **Document Processing**: Convert data to searchable documents
3. **Embedding Generation**: Sentence transformers vectorization
4. **Vector Storage**: ChromaDB storage with metadata
5. **Real-time Sync**: Automatic index updates

### AI Chat Workflow
1. **Query Reception**: User sends natural language query
2. **Query Classification**: Intent and context analysis
3. **Vector Search**: ChromaDB similarity search
4. **Context Building**: Retrieved documents + chat history
5. **LLM Processing**: LangChain + Ollama response generation
6. **Response Delivery**: AI response with source attribution

## 🔗 Key Integration Points

### Views → Service Layer
- Django views call `ChatbotService` for AI logic encapsulation
- Service layer handles complex business operations
- Clean separation of concerns

### ORM Queries → Templates
- KPI aggregations use Django ORM annotations (`Avg`, `Count`, `Sum`)
- JSON data passed to client-side Chart.js scripts
- Template context optimization

### LangChain & LLM Integration
- `RetrievalQAChain` for prompt templating and inference
- Context-aware response generation
- Fallback mechanisms for reliability

### Auto-indexing System
- Django signals trigger RAG indexing on data changes
- Real-time vector store synchronization
- Metadata preservation for source attribution

## 🛠️ Technology Stack

### Backend
- **Framework**: Django 4.x
- **Database**: SQLite (development), PostgreSQL (production ready)
- **ORM**: Django ORM with optimized queries
- **Task Queue**: Celery (optional)
- **Cache**: Redis

### NLP & AI
- **Sentiment Analysis**: FinBERT (`ProsusAI/finbert`)
- **Text Processing**: NLTK, BeautifulSoup, pandas
- **Vector Embeddings**: Sentence Transformers
- **LLM**: Ollama Llama 3 (local)
- **AI Framework**: LangChain
- **Vector Database**: ChromaDB

### Frontend
- **UI Framework**: Bootstrap 5
- **Charts**: Chart.js
- **JavaScript**: Vanilla JS with modern ES6+
- **Templates**: Django template system

### Data Processing
- **File Parsing**: pandas, openpyxl
- **Export**: ReportLab (PDF), xlsxwriter (Excel)
- **Validation**: Custom Django validators

## 📊 Data Flow Architecture

### Input Sources
- JIRA ticket exports (.xlsx/.csv)
- Team satisfaction surveys (.xlsx)
- Manual client notes and observations

### Processing Pipeline
- File validation and parsing
- NLP analysis and sentiment scoring
- KPI calculation and aggregation
- Vector embedding generation
- Dashboard data preparation

### Output Destinations
- Interactive web dashboards
- PDF analysis reports
- Excel data exports
- AI chat responses
- Vector knowledge base

## 🔒 Security & Performance

### Security Features
- User authentication and authorization
- File upload validation and sanitization
- CSRF protection on all forms
- SQL injection prevention via ORM

### Performance Optimizations
- Database query optimization with select_related/prefetch_related
- Lazy loading for large datasets
- Vector search indexing for fast retrieval
- Caching for frequently accessed data

## 🚀 Scalability Considerations

### Horizontal Scaling
- Stateless service design
- Database connection pooling
- Celery for distributed task processing
- Redis for session management

### Vertical Scaling
- Optimized database queries
- Efficient vector storage
- Memory-conscious NLP processing
- Streaming responses for large datasets

This architecture provides a robust, scalable foundation for advanced JIRA analysis with integrated AI capabilities, supporting both quantitative metrics and qualitative insights through a unified platform.
