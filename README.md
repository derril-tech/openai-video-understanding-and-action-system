# 🎬 Video Intelligence
**AI-Driven Video Understanding & Exploration Platform**

🌐 **[View Live Application](https://openai-video-understanding-and-acti.vercel.app)**

> **Transform video content into searchable, explorable knowledge. Upload a video, and watch as AI segments scenes, extracts key moments, and enables natural language search across temporal content—all in real-time.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1--mini-green.svg)](https://openai.com/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-black.svg)](https://vercel.com/)

---

## ✨ What It Does

Video Intelligence is a sophisticated multimodal AI platform that transforms video content into an interactive, searchable knowledge base. The system combines **computer vision**, **temporal reasoning**, and **semantic indexing** to enable natural language exploration of video content.

### Core Capabilities

1. **Multimodal Video Analysis** — Extracts frames, analyzes visual content, and generates structured metadata using GPT-4.1-mini vision capabilities
2. **Temporal Scene Segmentation** — Intelligently breaks videos into meaningful segments with precise boundary detection
3. **Semantic Vector Indexing** — Creates searchable embeddings using pgvector for instant, context-aware retrieval
4. **Interactive Exploration** — Natural language queries that jump directly to relevant moments in the video timeline

All powered by a production-ready architecture with real-time processing and seamless user experience.

---

## 🎯 Core Features

### 🤖 **Multimodal AI Processing**
- **Vision Analysis** — GPT-4.1-mini analyzes representative frames to extract titles, captions, summaries, and detect code/slides
- **Temporal Reasoning** — Understands video structure, scene boundaries, and temporal relationships between segments
- **Semantic Embeddings** — Generates vector representations for each segment enabling meaning-based search
- **Intelligent Summarization** — Aggregates segment-level insights into comprehensive video summaries

### 🔍 **Advanced Search & Discovery**
- **Semantic Search** — Query videos using natural language (e.g., "show me code demonstrations" or "find architecture slides")
- **Vector Similarity** — pgvector-powered similarity search with relevance scoring
- **Temporal Navigation** — Click search results to jump directly to precise timestamps
- **Context-Aware Results** — Results include timestamps, summaries, and visual indicators (code/slides)

### 🎨 **Interactive Video Experience**
- **Segmented Timeline** — Visual timeline with clickable segments showing scene boundaries
- **Real-Time Playback** — Synchronized player with current time indicators and segment highlighting
- **Smart Filtering** — Filter segments by code presence, slides, tags, or time ranges
- **Multiple View Modes** — Player, Transcript, Insights, Comparison, Playlist, and AI Chat views

### 💬 **AI-Powered Assistant**
- **Conversational Interface** — Ask questions about video content in natural language
- **Context-Aware Responses** — AI references specific segments and timestamps in answers
- **Conversation History** — Maintains context across multiple interactions
- **Actionable Insights** — Provides recommendations and highlights key moments

### 📊 **Rich Analytics & Insights**
- **Video Insights Dashboard** — Statistics, tag distribution, and timeline visualizations
- **Segment Analytics** — Code/slides detection, notable events, and content categorization
- **Export Capabilities** — Download video summaries as Markdown or PDF
- **Comparison Tools** — Side-by-side comparison of multiple videos

### 🎨 **Modern UI/UX**
- **Responsive Design** — Mobile-first with touch-optimized interactions (44px+ touch targets)
- **Dark/Light Mode** — Beautiful theme system with smooth transitions
- **State-Driven UI** — Smooth transitions without page reloads
- **Accessibility** — WCAG-compliant with proper ARIA labels and keyboard navigation

---

## 🏗️ Technical Architecture

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19.2 with App Router & Server Components |
| **TypeScript** | Type-safe development with strict mode |
| **Tailwind CSS** | Utility-first styling with semantic tokens |
| **shadcn/ui** | Accessible component library |
| **Lucide Icons** | Modern icon system |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance async Python API |
| **OpenAI SDK** | GPT-4.1-mini for vision & text analysis |
| **Pydantic v2** | Data validation & serialization |
| **FFmpeg** | Video processing & frame extraction |

### **AI & ML** 🤖
| Component | Technology | Purpose |
|-----------|------------|---------|
| **Vision Model** | GPT-4.1-mini | Frame analysis & structured extraction |
| **Text Model** | GPT-4.1-mini | Summarization & conversational AI |
| **Embeddings** | text-embedding-3-large | Vector generation for semantic search |
| **Vector Search** | pgvector | Similarity search over embeddings |

### **Data & Storage** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase Postgres** | Primary database with pgvector extension |
| **Supabase Storage** | Video file storage with signed URLs |
| **Upstash Redis** | Job queue, caching, and real-time events |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting (Next.js) |
| **Railway** | Backend API & worker services |

---

### Processing Pipeline

1. **Upload & Storage** — Video uploaded to Supabase Storage via signed URL
2. **Job Creation** — Processing job queued in Redis with progress tracking
3. **Video Analysis** — FFmpeg extracts frames, detects scene boundaries, probes duration
4. **Vision Processing** — GPT-4.1-mini analyzes representative frames per segment:
   - Generates titles, captions, and summaries
   - Detects code demonstrations and slide presentations
   - Identifies notable events and tags
5. **Embedding Generation** — Creates vector embeddings from segment text (title + summary + tags)
6. **Vector Indexing** — Stores embeddings in pgvector for semantic search
7. **Summary Aggregation** — Combines segment insights into video-level summary

---

## 📖 User Guide

### Getting Started

1. **Upload Video** — Click "Upload Video" and select an MP4, MOV, or AVI file (max 50MB)
2. **Processing** — Watch real-time progress as AI analyzes your video
3. **Explore** — Once processed, explore segments, search content, and interact with the timeline
4. **Search** — Use natural language queries like "show me code demos" or "find architecture slides"
5. **Chat** — Ask the AI assistant questions about the video content

### Understanding the Interface

| Feature | Description |
|---------|-------------|
| **Timeline** | Visual representation of video segments with clickable navigation |
| **Segment List** | Detailed view of all segments with titles, summaries, and metadata |
| **Search Panel** | Semantic search with relevance scores and timestamp links |
| **AI Chat** | Conversational interface for asking questions about video content |
| **Insights** | Analytics dashboard with statistics and visualizations |
| **Filters** | Filter segments by code presence, slides, tags, or time ranges |

### Pro Tips

- **Use specific queries** — "code demonstration" works better than "code"
- **Explore timeline** — Click segments to jump to specific moments
- **Try different views** — Transcript, Insights, and Comparison modes offer different perspectives
- **Ask follow-ups** — The AI chat maintains context across conversations
- **Export summaries** — Download video summaries for offline reference

---

## 🎨 Key Technical Highlights

### Multimodal AI Capabilities

- **Computer Vision** — Analyzes video frames to extract structured metadata
- **Temporal Reasoning** — Understands scene boundaries and temporal relationships
- **Natural Language Processing** — Generates summaries and enables conversational interaction
- **Semantic Understanding** — Creates meaning-based search through vector embeddings

### Production Architecture

- **Monorepo Structure** — npm workspaces for efficient dependency management
- **Async Processing** — Background workers for video analysis
- **Real-Time Updates** — Redis-based job progress and event streaming
- **Scalable Storage** — Supabase for videos and pgvector for embeddings
- **Type Safety** — Full TypeScript coverage with Pydantic validation

### Performance Optimizations

- **Vector Indexing** — pgvector for fast similarity search
- **Caching Strategy** — Redis for job state and frequently accessed data
- **Efficient Frame Extraction** — FFmpeg-based keyframe sampling
- **Optimized Embeddings** — Batch processing and efficient vector storage

---

## 📊 Performance Metrics

| Metric | Value |
|--------|-------|
| **Processing Time** | ~2-5 minutes for 5-minute video |
| **Search Latency** | < 2 seconds (including embedding generation) |
| **Frontend Bundle** | Optimized with Next.js code splitting |
| **Mobile Performance** | Fully responsive with touch-optimized UI |
| **API Response Time** | < 500ms for most endpoints |

---

## 🛡️ Security & Privacy

- ✅ **Secure Storage** — Videos stored in private Supabase buckets
- ✅ **Signed URLs** — Time-limited access tokens for uploads/downloads
- ✅ **API Rate Limiting** — Protection against abuse
- ✅ **CORS Protection** — Configured for production domains
- ✅ **Environment Variables** — All secrets stored securely
- ✅ **Input Validation** — File type, size, and duration limits enforced

---

## 🎯 Technical Achievements

This project demonstrates advanced capabilities in:

### **Multimodal AI Engineering**
- **Computer Vision** — Frame analysis and structured extraction using GPT-4.1-mini vision capabilities
- **Temporal Reasoning** — Scene segmentation, boundary detection, and temporal relationship understanding
- **Semantic Indexing** — Vector embeddings with pgvector for meaning-based search
- **Natural Language Understanding** — Conversational AI with context-aware responses

### **Full-Stack Development**
- **Modern React** — Next.js 16, React 19.2, Server Components, TypeScript
- **Python Backend** — FastAPI with async/await, Pydantic validation, background workers
- **Database Design** — PostgreSQL with pgvector, optimized schemas, RPC functions
- **Real-Time Systems** — Redis job queues, progress tracking, event streaming

### **Production Engineering**
- **Cloud Architecture** — Multi-service deployment (Vercel + Railway)
- **DevOps** — Monorepo management, environment configuration, CI/CD ready
- **Performance** — Vector indexing, caching strategies, optimized processing
- **Mobile-First** — Responsive design, touch optimization, accessibility

---

## 🙏 Acknowledgments

- **[OpenAI](https://openai.com/)** — GPT-4.1-mini for vision and text analysis
- **[Supabase](https://supabase.com/)** — Postgres with pgvector and storage
- **[Upstash](https://upstash.com/)** — Redis for job queues and caching
- **[Railway](https://railway.app/)** — Backend deployment platform
- **[Vercel](https://vercel.com/)** — Frontend hosting
- **[shadcn/ui](https://ui.shadcn.com/)** — Component library
- **[FFmpeg](https://ffmpeg.org/)** — Video processing

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

[Live Demo](https://openai-video-understanding-and-acti.vercel.app) • [Report Bug](https://github.com/your-username/openai-video-understanding-and-action-system-/issues) • [Request Feature](https://github.com/your-username/openai-video-understanding-and-action-system-/issues)

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
