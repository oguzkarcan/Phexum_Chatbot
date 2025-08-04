# Chatbot - AI Destekli Lead Yönetimi ve Bilgi Platformu

[![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)](https://nodejs.org/)
[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-blue.svg)](https://n8n.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue.svg)](https://www.postgresql.org/)
[![MCP](https://img.shields.io/badge/MCP-Protocol-orange.svg)](https://modelcontextprotocol.io/)

Chatbot, dil öğrenme platformu kullanıcıları için yapay zeka destekli müşteri iletişimi ve lead (potansiyel müşteri) yönetimi süreçlerini otomatikleştirmek amacıyla geliştirilmiş kapsamlı bir sistemdir.

## Özellikler

- **AI Destekli Sohbet**: Google Gemine ile doğal dil işleme
- **Otomatik Lead Yönetimi**: Potansiyel müşteri bilgilerini otomatik toplama ve kaydetme
- **Akıllı Bilgi Sistemi**: Pinecone vektör veritabanı ile FAQ ve kurs bilgilerini hızlı arama
- **Modüler Workflow Yapısı**: n8n tabanlı görsel iş akışı yönetimi
- **Gerçek Zamanlı İletişim**: SSE (Server-Sent Events) ile anlık veri akışı

### Core Technologies
- **n8n**: Workflow otomasyon platformu
- **Node.js**: Backend servisler için
- **PostgreSQL**: Veritabanı
- **MCP (Model Context Protocol)**: AI araçları için standart protokol

### AI & ML
- **Google Gemini 2.5 Flash**: Ana sohbet modeli
- **OpenAI GPT-3.5 Turbo**: Bilgi işleme ve sentez
- **OpenAI Embeddings**: Vektörleştirme işlemleri
- **Pinecone**: Vektör veritabanı

## Gereksinimler

### Sistem Gereksinimleri
- Node.js
- PostgreSQL
- n8n (self-hosted veya cloud)

### API Keys & Credentials
- Google Cloud API Key (Gemini için)
- OpenAI API Key
- Pinecone API Key
- PostgreSQL Connection String

## Kurulum

### 1. Repository'yi Klonlayın
```bash
git clone <repository-url>
cd chatbot
```

### 2. MCP Server Kurulumu
```bash
cd mcp-server
npm install
```

### 3. Mock Lead API Kurulumu
```bash
cd ../mock-lead-api
npm install
```

### 4. Veritabanı Kurulumu
```bash
# PostgreSQL'de veritabanı oluşturun
createdb chatbot

# .env dosyasını yapılandırın
cp .env.example .env
# PostgreSQL bağlantı bilgilerini girin
```

### 5. Environment Variables
```bash
# .env dosyasına ekleyin:
GOOGLE_API_KEY=your_google_api_key
OPENAI_API_KEY=your_openai_api_key
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_ENVIRONMENT=your_pinecone_environment
DATABASE_URL=postgresql://username:password@localhost:5432/chatbot
```

## Çalıştırma

### 1. MCP Server'ı Başlatın
```bash
cd mcp-server
npm start
# Server http://localhost:3001'de çalışacak
```

### 2. Mock Lead API'yi Başlatın
```bash
cd mock-lead-api
npm run dev
# API http://localhost:3000'de çalışacak
```

### 3. n8n Workflow'larını İçe Aktarın
1. n8n dashboard'unu açın
2. Her workflow dosyasını sırayla import edin:
   - `info/chatbot.json`
   - `lead/lead.json`
   - `info/info.json`
   - `info/embedding.json`


