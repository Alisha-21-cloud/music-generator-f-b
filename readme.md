# 🎵 AI Music Generator - Full Stack Application

# 🎵 AI Music Generator

A sophisticated web application for generating AI-powered music with customizable prompts, lyrics, and styles. Built with Next.js and the T3 Stack.


## 🚀 Features

### 🎼 AI Music Generation
- **Text-to-Music**: Generate complete songs from simple text descriptions
- **Custom Lyrics**: Create music with your own lyrics and vocal arrangements  
- **Style Prompts**: Specify genres, instruments, mood, tempo, and musical elements
- **Multi-Language Support**: Generate music in 19+ languages including English, Chinese, Spanish, Japanese, and more
- **Instrumental Generation**: Create pure instrumental tracks across various genres
- **Vocal Synthesis**: Generate vocals with different singing styles and techniques

### 🎛️ Advanced Controls  
- **Audio Duration**: Generate tracks from 30 seconds to 4+ minutes
- **Seed Control**: Reproducible generation with manual seed setting
- **Guidance Scale**: Fine-tune the adherence to your prompts (1-20 scale)
- **Inference Steps**: Balance between quality and generation speed (20-100 steps)
- **Style Mixing**: Combine multiple genres and influences

### ☁️ Cloud-Native Architecture
- **Serverless Backend**: Powered by Modal.com with automatic GPU scaling
- **Real-time Processing**: Generate 4-minute tracks in just 20 seconds on A100 GPU
- **S3 Integration**: Secure cloud storage for generated audio files and thumbnails
- **Auto-scaling**: Handle multiple concurrent requests efficiently

### 🖥️ Modern Frontend
- **Responsive Design**: Built with Next.js 15 and Tailwind CSS
- **Real-time Updates**: Live generation status and progress tracking
- **User Authentication**: Secure user accounts with Better-Auth
- **File Management**: Upload, organize, and manage your generated music
- **Category System**: Automatic genre and style categorization


## 🛠️ Tech Stack

### Frontend
- **Next.js 15** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Accessible component primitives
- **Lucide Icons** - Beautiful icon set

### Backend & Database
- **Prisma** - Type-safe database client and ORM
- **PostgreSQL** - Primary database
- **BetterAuth** - Modern authentication solution
- **Inngest** - Background job processing

### AI & Storage
- **Modal** - AI model hosting and inference
- **AWS S3** - File storage for generated music and thumbnails
- **Custom AI Pipeline** - Music generation with multiple endpoints

### Development Tools
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **TypeScript** - Static type checking


## 🚀 Getting Started

### Prerequisites
- Node.js 18+ and npm
- PostgreSQL database
- AWS S3 bucket
- Modal account for AI inference
- Polar account for payments

### Environment Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Alisha-21-cloud/music-generator.git
   cd music-generator
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Environment Configuration**:
   Create a `.env` file based on `.env.example`:
   ```bash
   cp .env.example .env
   ```

   Configure the following variables:
   ```env
   # Database
   DATABASE_URL="postgresql://user:password@localhost:5432/music_generator"

   # Authentication
   BETTER_AUTH_SECRET="your-secret-key"

   # AI Generation (Modal)
   MODAL_KEY="your-modal-key"
   MODAL_SECRET="your-modal-secret"
   GENERATE_FROM_DESCRIPTION="modal-endpoint-url"
   GENERATE_FROM_DESCRIBED_LYRICS="modal-endpoint-url"
   GENERATE_WITH_LYRICS="modal-endpoint-url"

   # AWS S3 Storage
   AWS_ACCESS_KEY_ID="your-aws-access-key"
   AWS_SECRET_ACCESS_KEY_ID="your-aws-secret-key"
   AWS_REGION="your-aws-region"
   S3_BUCKET_NAME="your-s3-bucket-name"

   # Payments (Polar)
   POLAR_ACCESS_TOKEN="your-polar-access-token"
   POLAR_WEBHOOK_SECRET="your-polar-webhook-secret"
   ```

4. **Database Setup**:
   ```bash
   # Generate Prisma client
   npx prisma generate
   
   # Run database migrations
   npm run db:migrate
   
   # (Optional) Open Prisma Studio
   npm run db:studio
   ```

5. **Start Development Server**:
   ```bash
   npm run dev
   ```

   Visit [http://localhost:3000](http://localhost:3000) to see the application.


## 📁 Project Structure

```
src/
├── actions/          # Server actions for data mutations
│   ├── generation.ts # Music generation logic
│   └── song.ts      # Song management actions
├── app/             # Next.js App Router
│   ├── (auth)/      # Authentication pages
│   ├── (main)/      # Main application pages
│   └── api/         # API endpoints
├── components/      # Reusable UI components
│   ├── create/      # Music creation interface
│   ├── home/        # Homepage components
│   ├── sidebar/     # Navigation sidebar
│   └── ui/          # Base UI components
├── hooks/           # Custom React hooks
├── inngest/         # Background job definitions
├── lib/             # Utility functions and configs
├── server/          # Server-side configurations
├── stores/          # State management (Zustand)
└── styles/          # Global styles
```


## 🎯 Usage Guide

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

### Music Generation Process

1. **Queue Creation**: Songs are queued with Inngest for processing
2. **Credit Check**: System verifies user has sufficient credits
3. **AI Processing**: Modal endpoints generate the music
4. **Storage**: Generated files are stored in AWS S3
5. **Notification**: User can play the completed song

### Managing Your Music

- **Track List**: View all your generated songs in the Create page
- **Rename Songs**: Click the edit icon to rename tracks
- **Publish**: Make your songs discoverable by the community
- **Download**: Save generated tracks to your device


## 🔧 Development

### Available Scripts

```bash
# Development
npm run dev          # Start development server with Turbo
npm run build        # Build for production
npm run start        # Start production server
npm run preview      # Build and start production server

# Database
npm run db:generate  # Generate Prisma client
npm run db:migrate   # Run database migrations
npm run db:push      # Push schema changes to database
npm run db:studio    # Open Prisma Studio

# Code Quality
npm run lint         # Run ESLint
npm run lint:fix     # Fix ESLint issues
npm run format:check # Check Prettier formatting
npm run format:write # Apply Prettier formatting
npm run typecheck    # Run TypeScript checks

# Utilities
npm run polar-webhooks # Start ngrok tunnel for webhooks
```

### Database Schema

Key models include:
- **User**: User accounts with authentication and credits
- **Song**: Generated music tracks with metadata
- **Like**: User likes on songs
- **Category**: AI-generated music categories
- **Session/Account**: Authentication sessions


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


## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Setup
1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes and add tests
4. Run the test suite: `npm test` and `pytest`
5. Commit your changes: `git commit -m 'Add feature'`
6. Push to the branch: `git push origin feature-name`
7. Submit a pull request

### Code Style
- **Python**: Follow PEP 8, use Black formatter
- **TypeScript**: Follow ESLint configuration
- **Commits**: Use conventional commit messages


## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.


## 🆘 Support

- **Documentation**: Check our [Wiki](../../wiki) for detailed guides
- **Issues**: Report bugs in [GitHub Issues](../../issues)
- **Discussions**: Join our [GitHub Discussions](../../discussions)
- **Email**: Contact us at [support@musicgenerator.com](mailto:support@musicgenerator.com)


## 🙏 Acknowledgments

Built with the amazing [T3 Stack](https://create.t3.gg/):
- **Next.js** - The React framework for production
- **NextAuth.js/BetterAuth** - Authentication for Next.js
- **Prisma** - Next-generation ORM for Node.js
- **Tailwind CSS** - A utility-first CSS framework
- **tRPC** - End-to-end typesafe APIs

Special thanks to:
- **Modal** - For AI model hosting and inference
- **Polar** - For seamless payment processing
- **Inngest** - For reliable background job processing
- **Radix UI** - For accessible component primitives

---

**Made with ❤️ for music creators and AI enthusiasts**

# 🎵 AI Music Generator - Full Stack Application

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![Next.js](https://img.shields.io/badge/Next.js-15.0+-black.svg)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue.svg)](https://typescriptjs.org)
[![Modal](https://img.shields.io/badge/Modal-Cloud-green.svg)](https://modal.com)
[![ACE-Step](https://img.shields.io/badge/ACE--Step-AI%20Model-purple.svg)](https://github.com/ace-step/ACE-Step)

A state-of-the-art AI-powered music generation platform that leverages the **ACE-Step** foundation model to create high-quality music from text prompts, custom lyrics, and style descriptions. Built with a modern full-stack architecture using Python backend on Modal.com and Next.js frontend.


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
- **[Modal.com](https://modal.com)**: Serverless cloud platform for Python applications
- **[Transformers](https://huggingface.co/transformers)**: Hugging Face library for AI model integration
- **[Diffusers](https://huggingface.co/docs/diffusers)**: State-of-the-art diffusion models
- **[Qwen2-7B](https://huggingface.co/Qwen/Qwen2-7B-Instruct)**: Large language model for lyrics and prompt generation
- **[SDXL-Turbo](https://huggingface.co/stabilityai/sdxl-turbo)**: Fast image generation for album covers
- **[Boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)**: AWS SDK for S3 storage
- **[Pydantic](https://pydantic.dev)**: Data validation and serialization

### Frontend (TypeScript/React)
- **[Next.js 15](https://nextjs.org)**: React framework with App Router
- **[TypeScript](https://typescriptjs.org)**: Type-safe development
- **[T3 Stack](https://create.t3.gg)**: Full-stack TypeScript framework
- **[Tailwind CSS](https://tailwindcss.com)**: Utility-first CSS framework
- **[Radix UI](https://radix-ui.com)**: Accessible component primitives
- **[Prisma](https://prisma.io)**: Type-safe database ORM
- **[Better-Auth](https://better-auth.com)**: Modern authentication for TypeScript
- **[Zustand](https://zustand.docs.pmnd.rs)**: Lightweight state management


## 📋 Prerequisites

- **Python 3.10+** with pip
- **Node.js 18+** with npm/yarn/pnpm
- **Git** for version control
- **Modal.com Account** for backend deployment
- **AWS Account** for S3 storage (optional for local development)


## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/Alisha-21-cloud/music-generator-f-b.git
cd music-generator-f-b
```

### 2. Backend Setup

#### Install Dependencies
```bash
cd backend
pip install -r requirements.txt
```

#### Install ACE-Step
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

#### Set Environment Variables
Create a `.env` file in the backend directory:
```bash
# AWS S3 Configuration (for cloud storage)
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
S3_BUCKET_NAME=your_s3_bucket_name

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

#### Configure Environment
Copy `.env.example` to `.env.local` and configure:
```bash
# Database
DATABASE_URL="your_database_connection_string"

# Authentication
BETTER_AUTH_SECRET="your_secret_key"
BETTER_AUTH_URL="http://localhost:3000"

# AWS S3 (for file uploads)
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
S3_BUCKET_NAME=your_s3_bucket_name

# Backend API
NEXT_PUBLIC_API_URL="your_modal_deployment_url"
```

#### Initialize Database
```bash
npx prisma migrate dev
npx prisma generate
```

#### Start Development Server
```bash
npm run dev
# or
yarn dev  
# or
pnpm dev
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
```json
{
  "s3_key": "unique_audio_file_key.wav",
  "cover_image_s3_key": "unique_image_key.png", 
  "categories": ["Pop", "Electronic", "Energetic"]
}
```


## 🧪 Testing

### Backend Testing
```bash
cd backend
python -m pytest tests/
```

### Frontend Testing  
```bash
cd frontend
npm run test
# or
yarn test
```


## 📊 Performance

### ACE-Step Model Performance
- **A100 GPU**: 4-minute track in ~20 seconds (27.27x real-time)
- **RTX 4090**: 4-minute track in ~25 seconds (34.48x real-time)  
- **RTX 3090**: 4-minute track in ~47 seconds (12.76x real-time)
- **M2 Max**: 4-minute track in ~4 minutes (2.27x real-time)

### Scalability
- **Concurrent Users**: Auto-scales to handle 1000+ simultaneous requests
- **Storage**: Unlimited with AWS S3 integration
- **Processing**: Serverless architecture ensures optimal resource utilization


## 🛡️ Security

- **Authentication**: Secure user authentication with Better-Auth
- **API Protection**: All endpoints require proper authentication
- **Data Validation**: Pydantic models ensure type safety
- **File Security**: S3 pre-signed URLs for secure file access
- **Environment Variables**: Sensitive configuration stored securely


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

---

**Built with ❤️ by the Music Generator Team**

⭐ **Star this repository if you find it helpful!**