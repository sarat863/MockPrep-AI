<div align="center">

# 🎙️ InterviewPrep.AI

### **Next-Generation AI Mock Interview & Feedback Platform**

An intelligent, real-time voice-interactive mock interview platform engineered to help software engineers and tech professionals prepare, practice, and excel in modern technical and behavioral interviews.

[![Next.js](https://img.shields.io/badge/Next.js-15.2.3-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-2.0_Flash-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Vapi AI](https://img.shields.io/badge/Vapi_AI-Voice_SDK-FF4F00?style=for-the-badge)](https://vapi.ai/)
[![Firebase](https://img.shields.io/badge/Firebase-Admin_%26_Auth-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

<br />

[Features](#-key-features) • [System Architecture](#-system-architecture) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [Environment Variables](#-environment-variables) • [Feedback Rubric](#-evaluation--feedback-rubric) • [License](#-license)

</div>

---

## 📖 Overview

**InterviewPrep.AI** simulates authentic, high-pressure job interviews using real-time conversational voice AI. Candidates can generate tailored interview sessions for specific engineering roles, seniority levels, and technology stacks. 

During the session, candidates speak directly with an AI interviewer equipped with speech recognition and natural voice synthesis. Upon completion, the platform delivers an in-depth, structured performance assessment across 5 core evaluation dimensions with actionable feedback and scoring.

---

## ✨ Key Features

- 🎙️ **Real-Time Voice AI Interviewer**
  - Interactive speech-to-speech conversations powered by **Vapi Web SDK**, **Deepgram Nova-2** transcription, and **ElevenLabs** natural voice synthesis.
  - Live audio reactivity, real-time speech indicators, and dynamic transcription captions.

- 🧠 **Dynamic Question Synthesis with Gemini 2.0 Flash**
  - AI-generated question sets tailored to job title, seniority level (Junior, Mid, Senior), technology stack, and interview type (Technical, Behavioral, or Mixed).

- 📊 **Comprehensive 5-Dimension Evaluation Engine**
  - Detailed scoring (0–100) with category-specific breakdown:
    1. **Communication Skills**: Clarity, structure, articulation.
    2. **Technical Knowledge**: Conceptual depth, accuracy, domain expertise.
    3. **Problem-Solving**: Analytical approach, edge-case consideration, solution structuring.
    4. **Cultural & Role Fit**: Alignment with team values, collaboration mindset, industry standards.
    5. **Confidence & Clarity**: Poise, decisiveness, fluency under pressure.

- 💡 **Actionable Strengths & Improvement Insights**
  - Point-by-point breakdown of what the candidate did well and specific areas needing refinement.
  - Comprehensive executive summary assessment for quick review.

- 🔐 **Secure Authentication & Session Management**
  - Client-side Firebase Authentication paired with server-side Firebase Admin `httpOnly` session cookies for secure route protection.

- 🗃️ **Interview History & Retake Capabilities**
  - Track progress over time, review past interview transcripts and feedback reports, or retake interviews to measure improvement.

- 🎨 **Sleek, Modern Dark UI / UX**
  - Built with **Next.js 15 App Router**, **React 19**, **Tailwind CSS v4**, **Radix UI**, **Lucide Icons**, and dynamic tech stack badges powered by DevIcons.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Client["🖥️ Client (Next.js 15 + React 19)"]
        UI["User Interface (Dashboard / Call View)"]
        VapiClient["Vapi Web SDK (@vapi-ai/web)"]
        MicAudio["Microphone & Audio Stream"]
    end

    subgraph VoiceEngine["🎙️ Real-Time Voice Infrastructure"]
        VapiCore["Vapi AI Voice Orchestrator"]
        Deepgram["Deepgram Nova-2 (ASR)"]
        ElevenLabs["ElevenLabs Neural Voice (TTS)"]
        OpenAI_LLM["GPT-4 Voice Assistant"]
    end

    subgraph Backend["⚙️ Next.js Backend & Server Actions"]
        AuthActions["Server Actions (auth.action.ts)"]
        GeneralActions["Server Actions (general.action.ts)"]
        VapiGenAPI["API Route: /api/vapi/generate"]
        FeedbackAPI["API Route: /api/interview/[id]/feedback"]
    end

    subgraph AIService["🤖 AI Intelligence Layer"]
        GeminiFlash["Google Gemini 2.0 Flash (@ai-sdk/google)"]
        ZodSchema["Structured JSON Schema (feedbackSchema)"]
    end

    subgraph DataStore["🔥 Firebase Ecosystem"]
        FirebaseAuth["Firebase Auth"]
        FirebaseAdmin["Firebase Admin SDK"]
        Firestore["Cloud Firestore Database"]
    end

    %% Client Voice Connections
    MicAudio <--> VapiClient
    VapiClient <--> VapiCore
    VapiCore --> Deepgram
    VapiCore --> ElevenLabs
    VapiCore <--> OpenAI_LLM

    %% Client App Connections
    UI --> AuthActions
    UI --> GeneralActions
    UI --> VapiGenAPI
    VapiClient -. "Transcript on Finish" .-> FeedbackAPI

    %% Backend integrations
    AuthActions <--> FirebaseAdmin
    GeneralActions <--> FirebaseAdmin
    FirebaseAdmin <--> Firestore
    FirebaseAuth <--> FirebaseAdmin

    %% Generation and Feedback
    VapiGenAPI --> GeminiFlash
    GeminiFlash --> Firestore
    FeedbackAPI --> GeminiFlash
    GeminiFlash --> ZodSchema
    FeedbackAPI --> Firestore
```

---

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Framework & Runtime** | [Next.js 15 (App Router)](https://nextjs.org/), [React 19](https://react.dev/), [Node.js](https://nodejs.org/) |
| **Language & Tooling** | [TypeScript 5](https://www.typescriptlang.org/), [Turbopack](https://turbo.build/pack) |
| **Styling & Components** | [Tailwind CSS v4](https://tailwindcss.com/), [Radix UI](https://www.radix-ui.com/), [Lucide React](https://lucide.dev/), [Sonner](https://sonner.emilkowal.ski/) |
| **Form Handling & Validation** | [React Hook Form](https://react-hook-form.com/), [Zod](https://zod.dev/) |
| **AI & LLM Services** | [Google Gemini 2.0 Flash](https://ai.google.dev/) via [Vercel AI SDK (`ai` + `@ai-sdk/google`)](https://sdk.vercel.ai/) |
| **Voice & Speech AI** | [Vapi AI](https://vapi.ai/) (`@vapi-ai/web`), [Deepgram Nova-2](https://deepgram.com/), [ElevenLabs](https://elevenlabs.io/) |
| **Authentication & Database** | [Firebase Auth](https://firebase.google.com/docs/auth), [Firebase Admin SDK](https://firebase.google.com/docs/admin/setup), [Cloud Firestore](https://firebase.google.com/docs/firestore) |
| **Utilities** | [Day.js](https://day.js.org/), [clsx](https://github.com/lukeed/clsx), [tailwind-merge](https://github.com/dcastil/tailwind-merge), [Devicon](https://devicon.dev/) |

---

## 📁 Project Structure

```text
AI_Mock_Interview_Platform/
├── app/
│   ├── (auth)/                  # Authentication route group (Sign-in & Sign-up)
│   │   ├── layout.tsx
│   │   ├── sign-in/
│   │   └── sign-up/
│   ├── (root)/                  # Protected application pages
│   │   ├── layout.tsx           # Global navigation & authentication guard
│   │   ├── page.tsx             # Main dashboard (User interviews & Available interviews)
│   │   └── interview/
│   │       ├── page.tsx         # Voice interview generator agent
│   │       └── [id]/
│   │           ├── page.tsx     # Active interview session room
│   │           └── feedback/
│   │               └── page.tsx # Comprehensive feedback & score report
│   ├── api/
│   │   ├── interview/[id]/feedback/route.ts # AI feedback scoring & evaluation API
│   │   └── vapi/generate/route.ts          # AI interview question generation API
│   ├── globals.css              # Custom styles, design tokens & animations
│   └── layout.tsx               # Root application layout
├── components/
│   ├── ui/                      # Radix UI primitives & form controls
│   ├── Agent.tsx                # Real-time Vapi voice agent & visualizer
│   ├── AuthForm.tsx             # Reusable authentication form component
│   ├── DisplayTechIcons.tsx     # Dynamic tech stack badge resolver
│   ├── FormField.tsx            # Custom styled input field wrapper
│   └── InterviewCard.tsx        # Dashboard interview card preview
├── constants/
│   └── index.ts                 # Assistant configs, prompt guidelines & Zod schemas
├── firebase/
│   ├── admin.ts                 # Firebase Admin initialization (Server)
│   └── client.ts                # Firebase client-side SDK configuration
├── lib/
│   ├── actions/
│   │   ├── auth.action.ts       # Authentication & session cookie server actions
│   │   └── general.action.ts    # Firestore query actions (interviews & feedback)
│   ├── utils.ts                 # Class merger & DevIcon lookup utilities
│   └── vapi.sdk.ts              # Client-side Vapi instance initializer
├── public/                      # Static assets, covers, avatars & icons
├── types/
│   └── index.d.ts               # Global TypeScript definitions & interfaces
├── .env.example                 # Environment variables template
├── package.json                 # Project dependencies and npm scripts
└── tsconfig.json                # TypeScript configuration
```

---

## 🚀 Getting Started

Follow these steps to set up and run the project locally.

### 1. Prerequisites

Ensure you have the following installed on your machine:
- **Node.js**: `v18.18.0` or higher (Node 20+ recommended)
- **Package Manager**: `npm`, `pnpm`, `yarn`, or `bun`
- A **[Firebase Project](https://console.firebase.google.com/)** with Authentication & Firestore enabled
- A **[Google AI Studio API Key](https://aistudio.google.com/)** (Gemini)
- A **[Vapi AI Account](https://vapi.ai/)** with a public web token

---

### 2. Clone the Repository

```bash
git clone https://github.com/sarat863/MockPrep-AI.git
cd MockPrep-AI
```

---

### 3. Install Dependencies

```bash
npm install
```

---

### 4. Configure Environment Variables

Create a `.env.local` file in the root directory by copying `.env.example`:

```bash
cp .env.example .env.local
```

Populate `.env.local` with your credentials:

```env
# ==========================================
# Firebase Admin Credentials (Server-side)
# ==========================================
FIREBASE_PROJECT_ID=your_firebase_project_id
FIREBASE_CLIENT_EMAIL=your_service_account_client_email
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nYOUR_KEY_HERE\n-----END PRIVATE KEY-----\n"

# ==========================================
# Google Gemini API
# ==========================================
GEMINI_API_KEY=your_gemini_api_key

# ==========================================
# Vapi AI Voice Configuration
# ==========================================
NEXT_PUBLIC_VAPI_WEB_TOKEN=your_vapi_public_web_token
NEXT_PUBLIC_VAPI_WORKFLOW_ID=your_vapi_workflow_id
```

> [!TIP]
> To get Firebase Admin credentials:
> 1. Open [Firebase Console](https://console.firebase.google.com/) → **Project Settings** → **Service Accounts**.
> 2. Click **Generate New Private Key** and download the JSON file.
> 3. Copy `project_id`, `client_email`, and `private_key` into `.env.local`.

---

### 5. Run the Development Server

Start the local Next.js development server with Turbopack:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🔐 Environment Variables

| Variable | Scope | Description |
| :--- | :--- | :--- |
| `FIREBASE_PROJECT_ID` | Server | Firebase project identifier for Firebase Admin SDK |
| `FIREBASE_CLIENT_EMAIL` | Server | Service account client email for administrative authentication |
| `FIREBASE_PRIVATE_KEY` | Server | Service account private key for Firebase Admin authorization |
| `GEMINI_API_KEY` | Server | Google Gemini API key for question synthesis and feedback generation |
| `NEXT_PUBLIC_VAPI_WEB_TOKEN` | Client | Public token used by `@vapi-ai/web` to initialize voice sessions |
| `NEXT_PUBLIC_VAPI_WORKFLOW_ID` | Client | Workflow ID for voice-based interview prompt configuration |

---

## 🎯 Evaluation & Feedback Rubric

When an interview session finishes, the conversation transcript is automatically analyzed by **Gemini 2.0 Flash** using a structured Zod schema (`feedbackSchema`) to produce an objective, multi-point evaluation:

```typescript
feedbackSchema = z.object({
  totalScore: z.number(), // 0 to 100 Overall Score
  categoryScores: [
    { name: "Communication Skills", score: number, comment: string },
    { name: "Technical Knowledge", score: number, comment: string },
    { name: "Problem Solving", score: number, comment: string },
    { name: "Cultural Fit", score: number, comment: string },
    { name: "Confidence and Clarity", score: number, comment: string }
  ],
  strengths: string[],            // Key demonstrated strengths
  areasForImprovement: string[],  // Specific constructive guidance
  finalAssessment: string         // Executive summary & hiring recommendation
});
```

---

## 🔄 User Workflow

```text
[ Sign Up / Sign In ]
         │
         ▼
[ Dashboard ] ───► [ Select Existing Interview ] ───┐
         │                                          │
         ▼ (or create new)                          ▼
[ Generate Custom Interview (Gemini) ] ───► [ Start Voice Call (Vapi) ]
                                                    │
                                                    ▼
                                            [ Speak & Answer Questions ]
                                                    │
                                                    ▼
                                            [ End Call ]
                                                    │
                                                    ▼
                                    [ Structured Feedback & Scoring (Gemini) ]
                                                    │
                                                    ▼
                                            [ Review & Retake ]
```

---

## 🤝 Contributing

Contributions are welcome! If you'd like to improve features, fix bugs, or suggest enhancements:

1. **Fork** the repository
2. **Create** your feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'feat: Add AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

---

<div align="center">

Made with ❤️ for developers aiming to ace their next technical interview.

</div>
