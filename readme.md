# 🎵 AI Music Generator - Full Stack Platform

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![Next.js](https://img.shields.io/badge/Next.js-15.0+-black.svg)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue.svg)](https://typescriptjs.org)
[![Modal](https://img.shields.io/badge/Modal-Cloud-green.svg)](https://modal.com)
[![ACE-Step](https://img.shields.io/badge/ACE--Step-AI%20Model-purple.svg)](https://github.com/ace-step/ACE-Step)

A sophisticated full-stack AI music generation platform that combines the power of the **ACE-Step** foundation model with a modern web application interface. Generate high-quality music from text prompts, custom lyrics, and style descriptions with a complete user-friendly web experience.

## ✨ Features

### 🎼 AI Music Generation
- **Text-to-Music**: Generate complete songs from simple text descriptions
- **Custom Lyrics Mode**: Create music with your own lyrics and vocal arrangements  
- **Style Prompts**: Specify genres, instruments, mood, tempo, and musical elements
- **Multi-Language Support**: Generate music in 19+ languages including English, Chinese, Spanish, Japanese, and more
- **Instrumental Generation**: Create pure instrumental tracks across various genres
- **Advanced Controls**: Fine-tune audio duration (30s-4+ minutes), guidance scale, inference steps, and seed control

### 🎵 Music Discovery & Management
- **Browse Published Songs**: Discover music created by the community
- **Trending Section**: See what's popular in the last 48 hours
- **Category-based Organization**: Music automatically categorized by AI
- **Like System**: Like and save your favorite tracks
- **Personal Music Library**: Track your generated songs and manage collections

### 🎧 Integrated Music Player
- **Built-in Audio Player**: Play songs directly in the browser
- **Progress Control**: Seek to any position in the track
- **Volume Control**: Adjustable volume with visual feedback
- **Download Support**: Download generated tracks in high quality
- **Playlist Management**: Organize and play your music collections

### 👤 User Management & Authentication
- **Secure Authentication**: Email/password authentication via BetterAuth
- **User Profiles**: Personal dashboards with generation history
- **Credit System**: Token-based system for music generation
- **Customer Portal**: Integrated billing and subscription management

### 💳 Monetization System
- **Flexible Pricing Tiers**:
  - Small Package: 10 credits
  - Medium Package: 25 credits  
  - Large Package: 50 credits
- **Polar Integration**: Seamless payment processing
- **Credit Management**: Automatic credit deduction and top-ups

### 🎛️ Advanced AI Controls  
- **Variations Generation**: Create multiple versions with slight differences
- **Repainting**: Selectively regenerate specific sections of music
- **Lyric Editing**: Modify lyrics while preserving melody and accompaniment
- **Style Mixing**: Combine multiple genres and influences
- **Seed Control**: Reproducible generation with manual seed setting

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Frontend      │    │    Backend       │    │   AI Models     │
│   (Next.js)     │◄──►│   (Modal.com)    │◄──►│   ACE-Step      │
│                 │    │                  │    │   Qwen2-7B      │
│ • T3 Stack      │    │ • Python 3.10+  │    │   SDXL-Turbo    │
│ • TypeScript    │    │ • ACE-Step       │    │                 │
│ • Tailwind CSS  │    │ • Transformers   │    │                 │
│ • Prisma        │    │ • Diffusers      │    │                 │
│ • Better-Auth   │    │ • AWS S3         │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## 🛠️ Technology Stack

### Backend (Python)
- **[ACE-Step](https://github.com/ace-step/ACE-Step)**: Open-source music generation foundation model
- **[Modal.com](https://modal.com)**: Serverless cloud platform with auto-scaling GPU infrastructure
- **[Transformers](https://huggingface.co/transformers)**: Hugging Face library for AI model integration
- **[Qwen2-7B](https://huggingface.co/Qwen/Qwen2-7B-Instruct)**: Large language model for lyrics and prompt generation
- **[SDXL-Turbo](https://huggingface.co/stabilityai/sdxl-turbo)**: Fast image generation for album covers
- **[Boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)**: AWS SDK for S3 storage
- **[Pydantic](https://pydantic.dev)**: Data validation and serialization

### Frontend & Web Application
- **[Next.js 15](https://nextjs.org)**: React framework with App Router
- **[TypeScript](https://typescriptjs.org)**: Type-safe development
- **[T3 Stack](https://create.t3.gg)**: Full-stack TypeScript framework
- **[Tailwind CSS](https://tailwindcss.com)**: Utility-first CSS framework
- **[Radix UI](https://radix-ui.com)**: Accessible component primitives
- **[Lucide Icons](https://lucide.dev)**: Beautiful icon set

### Database & Storage
- **[Prisma](https://prisma.io)**: Type-safe database ORM
- **[PostgreSQL](https://postgresql.org)**: Primary database
- **[AWS S3](https://aws.amazon.com/s3/)**: Cloud storage for generated music and thumbnails

### Authentication & Payments
- **[Better-Auth](https://better-auth.com)**: Modern authentication solution
- **[Polar](https://polar.sh)**: Payment processing and subscription management

### Development & Deployment
- **[Modal](https://modal.com)**: Backend deployment and GPU scaling
- **[Inngest](https://inngest.com)**: Background job processing
- **[ESLint](https://eslint.org)**: Code linting
- **[Prettier](https://prettier.io)**: Code formatting

## 📋 Prerequisites

- **Python 3.10+** with pip
- **Node.js 18+** with npm/yarn/pnpm
- **Git** for version control
- **Modal.com Account** for backend deployment
- **AWS Account** for S3 storage
- **PostgreSQL Database** for the web application

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/Alisha-21-cloud/music-generator-f-b.git
cd music-generator-f-b
```

### 2. Backend Setup

#### Install Python Dependencies
```bash
cd backend
pip install -r requirements.txt
```

#### Install ACE-Step AI Model
```bash
cd ACE-Step
pip install -e .
cd ..
```

#### Configure Modal
```bash
pip install modal
modal setup  # Follow authentication prompts
```

#### Set Backend Environment Variables
Create a `.env` file in the backend directory:
```env
# AWS S3 Configuration
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
S3_BUCKET_NAME=your_s3_bucket_name
AWS_REGION=your_aws_region

# Modal Configuration
MODAL_TOKEN_ID=your_modal_token_id
MODAL_TOKEN_SECRET=your_modal_token_secret
```

#### Deploy Backend to Modal
```bash
modal deploy main.py
```

### 3. Frontend Setup

#### Install Dependencies  
```bash
cd ../frontend
npm install
# or
yarn install
# or
pnpm install
```

#### Configure Frontend Environment
Copy `.env.example` to `.env.local` and configure:
```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/music_generator"

# Authentication
BETTER_AUTH_SECRET="your-secret-key"
BETTER_AUTH_URL="http://localhost:3000"

# AI Generation Endpoints (Modal)
GENERATE_FROM_DESCRIPTION="https://your-modal-deployment-url/generate_from_description"
GENERATE_FROM_DESCRIBED_LYRICS="https://your-modal-deployment-url/generate_with_described_lyrics"
GENERATE_WITH_LYRICS="https://your-modal-deployment-url/generate_with_lyrics"

# AWS S3 (for file uploads)
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY_ID=your_aws_secret_key
AWS_REGION=your_aws_region
S3_BUCKET_NAME=your_s3_bucket_name

# Payments (Polar)
POLAR_ACCESS_TOKEN="your-polar-access-token"
POLAR_WEBHOOK_SECRET="your-polar-webhook-secret"
```

#### Initialize Database
```bash
npx prisma generate
npx prisma migrate dev
```

#### Start Development Server
```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) to see the application.

## 📖 API Documentation

### Music Generation Endpoints

#### 1. Generate from Description
```bash
POST /generate_from_description
```
**Request Body:**
```json
{
  "full_described_song": "upbeat electronic dance music with synthesizers",
  "audio_duration": 180.0,
  "seed": -1,
  "guidance_scale": 15.0,
  "infer_step": 60,
  "instrumental": false
}
```

#### 2. Generate with Custom Lyrics  
```bash
POST /generate_with_lyrics
```
**Request Body:**
```json
{
  "prompt": "pop rock, guitar, drums, energetic",
  "lyrics": "[verse]\nWalking down the street...\n[chorus]\nThis is my song...",
  "audio_duration": 180.0,
  "guidance_scale": 15.0,
  "infer_step": 60
}
```

#### 3. Generate with Described Lyrics
```bash
POST /generate_with_described_lyrics  
```
**Request Body:**
```json
{
  "prompt": "folk acoustic, guitar, gentle",
  "described_lyrics": "lyrics about friendship and memories",
  "audio_duration": 180.0,
  "guidance_scale": 15.0
}
```

### Response Format
All endpoints return:
```json
{
  "s3_key": "unique_audio_file_key.wav",
  "cover_image_s3_key": "unique_image_key.png", 
  "categories": ["Pop", "Electronic", "Energetic"]
}
```

## 📁 Project Structure

```
music-generator-f-b/
├── backend/                 # Python backend with Modal.com
│   ├── ACE-Step/           # AI model submodule
│   ├── main.py             # Modal endpoints and music generation
│   ├── prompts.py          # LLM prompts for lyrics/style generation
│   └── requirements.txt    # Python dependencies
├── frontend/               # Next.js web application (submodule)
│   ├── src/
│   │   ├── app/           # Next.js App Router
│   │   ├── components/    # React components
│   │   ├── hooks/         # Custom React hooks
│   │   ├── lib/           # Utility functions
│   │   └── stores/        # State management
│   ├── prisma/            # Database schema and migrations
│   └── package.json       # Node.js dependencies
├── .gitmodules            # Git submodule configuration
└── README.md              # This file
```

## 🎵 Usage Guide

### Creating Music

1. **Navigate to Create Page**: Click "Create" in the sidebar
2. **Choose Generation Mode**:
   - **Simple**: Describe your song in natural language
   - **Custom**: Specify style, lyrics, and other parameters
3. **Configure Options**:
   - Toggle instrumental mode
   - Add style tags from suggestions
   - Write or describe lyrics
4. **Generate**: Click "Create" to queue your song

### Text Prompts Best Practices
Use descriptive tags and musical elements:
```
"acoustic folk, fingerpicked guitar, harmonica, storytelling, 120 bpm, major key"
"hip-hop, trap beats, 808 drums, synthesizer, aggressive, minor key, 140 bpm"
"jazz standard, saxophone, piano, swing rhythm, smooth, sophisticated"
```

### Lyrics Format
Structure your lyrics with tags:
```
[intro]
Instrumental introduction...

[verse] 
First verse lyrics here...

[chorus]
Catchy chorus lyrics...

[bridge]
Bridge section...

[outro]
Ending lyrics...
```

### Style Guidelines
- **Genre**: pop, rock, jazz, electronic, folk, hip-hop, classical, etc.
- **Instruments**: guitar, piano, drums, synthesizer, violin, saxophone, etc.
- **Mood**: energetic, calm, aggressive, melancholic, uplifting, dark, etc.
- **Tempo**: "120 bpm", "fast tempo", "slow ballad", etc.
- **Key**: "major key", "minor key", "C major", "A minor", etc.

## 🖥️ Performance

### ACE-Step Model Performance
- **A100 GPU**: 4-minute track in ~20 seconds (27.27x real-time)
- **RTX 4090**: 4-minute track in ~25 seconds (34.48x real-time)  
- **RTX 3090**: 4-minute track in ~47 seconds (12.76x real-time)
- **M2 Max**: 4-minute track in ~4 minutes (2.27x real-time)

### Scalability
- **Concurrent Users**: Auto-scales to handle 1000+ simultaneous requests
- **Storage**: Unlimited with AWS S3 integration
- **Processing**: Serverless architecture ensures optimal resource utilization

## 🚀 Deployment

### Backend Deployment (Modal)

1. **Configure Production Secrets:**
```bash
modal secret create music-gen-secret \
  AWS_ACCESS_KEY_ID=your_key \
  AWS_SECRET_ACCESS_KEY=your_secret \
  S3_BUCKET_NAME=your_bucket
```

2. **Deploy to Production:**
```bash
modal deploy main.py --name music-generator-production
```

### Frontend Deployment (Vercel)

1. **Install Vercel CLI:**
```bash
npm install -g vercel
```

2. **Deploy to Vercel:**
```bash
cd frontend
vercel --prod
```

3. **Configure Environment Variables** in Vercel dashboard with production values.

### Alternative Deployment Options
- **Docker**: Using included Docker configuration
- **Netlify**: With appropriate build settings  
- **Self-hosted**: On any Node.js compatible platform

## 🧪 Development

### Available Scripts

```bash
# Frontend Development
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server

# Database Management
npm run db:generate  # Generate Prisma client
npm run db:migrate   # Run database migrations
npm run db:studio    # Open Prisma Studio

# Code Quality
npm run lint         # Run ESLint
npm run lint:fix     # Fix ESLint issues
npm run format:check # Check Prettier formatting
npm run format:write # Apply Prettier formatting

# Backend Development
modal deploy main.py  # Deploy backend to Modal
modal serve main.py   # Run backend locally
```

### Development Guidelines
- **Code Style**: Follow ESLint and Prettier configurations
- **Type Safety**: Maintain TypeScript strict mode compliance
- **Testing**: Add tests for new features
- **Documentation**: Update README for significant changes

## 🛡️ Security

- **Authentication**: Secure user authentication with Better-Auth
- **API Protection**: All endpoints require proper authentication
- **Data Validation**: Pydantic models ensure type safety
- **File Security**: S3 pre-signed URLs for secure file access
- **Environment Variables**: Sensitive configuration stored securely

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the Repository**
2. **Create Feature Branch**: `git checkout -b feature/amazing-feature`
3. **Make Changes**: Follow development guidelines
4. **Run Tests**: Ensure all tests pass
5. **Commit Changes**: `git commit -m 'Add amazing feature'`
6. **Push to Branch**: `git push origin feature/amazing-feature`
7. **Open Pull Request**

### Code Style
- **Python**: Follow PEP 8, use Black formatter
- **TypeScript**: Follow ESLint configuration
- **Commits**: Use conventional commit messages

## 🗺️ Roadmap

### Version 1.1 (Coming Soon)
- [ ] Voice cloning capabilities
- [ ] Audio-to-audio generation
- [ ] Real-time generation streaming
- [ ] Mobile app support

### Version 1.2 (Future)
- [ ] Collaborative music creation
- [ ] Advanced audio editing tools
- [ ] Plugin marketplace
- [ ] API rate limiting and analytics

## 📝 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **[ACE-Step Team](https://github.com/ace-step/ACE-Step)**: For the incredible open-source music generation model
- **[Modal.com](https://modal.com)**: For providing excellent serverless infrastructure
- **[T3 Stack Community](https://create.t3.gg)**: For the amazing full-stack framework
- **[Hugging Face](https://huggingface.co)**: For hosting and providing access to AI models

Built with the amazing [T3 Stack](https://create.t3.gg/) and powered by cutting-edge AI technology.

## 🆘 Support

- **Documentation**: Check our repository [Wiki](../../wiki) for detailed guides
- **Issues**: Report bugs in [GitHub Issues](../../issues)
- **Discussions**: Join our [GitHub Discussions](../../discussions)
- **Email**: Contact us for enterprise support

---

**Built with ❤️ for music creators and AI enthusiasts**

⭐ **Star this repository if you find it helpful!**