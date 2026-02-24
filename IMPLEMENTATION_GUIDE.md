# Complete Step-by-Step Implementation Guide
## Building the HeyGen-Like AI Video Platform

This guide walks you through building the entire platform from scratch, phase by phase, with concrete steps and file structure.

---

## Phase 0: Prerequisites & Setup (Day 1)

### Step 0.1 — Development Environment
- [ ] Install: Node.js 20+, Python 3.11+, Docker, Git
- [ ] Install: PostgreSQL, Redis (or use Docker for both)
- [ ] Create accounts: AWS/GCP (or Cloudflare R2), TTS API (ElevenLabs/OpenAI)
- [ ] Optional: GPU cloud account (RunPod/Lambda Labs) for self-hosted lip-sync

### Step 0.2 — Project Structure
Create the monorepo structure:

```
ai-video-generation/
├── apps/
│   ├── api/                 # Backend API (Node.js or Python)
│   ├── studio/              # Web Studio (Next.js)
│   └── worker/              # Video processing worker (Python)
├── packages/
│   └── shared/              # Shared types, constants
├── docker/
│   ├── Dockerfile.api
│   ├── Dockerfile.worker
│   └── docker-compose.yml
├── scripts/                 # DB migrations, seed data
└── docs/                    # Architecture, API docs
```

### Step 0.3 — Initialize Repos
```bash
# Create root package.json (optional: pnpm workspaces)
cd ai-video-generation
pnpm init

# Create API
mkdir -p apps/api && cd apps/api
pnpm init
pnpm add express cors dotenv helmet bcrypt jsonwebtoken
pnpm add pg redis bull
pnpm add -D typescript @types/node ts-node

# Create Studio (frontend)
cd ../studio
pnpm create next-app@latest . --typescript --tailwind --app
pnpm add @tanstack/react-query axios zustand

# Create Worker
cd ../worker
python -m venv venv
pip install celery redis sqlalchemy boto3 pydantic
```

---

## Phase 1: Foundation (Days 2–5)

### Step 1.1 — Database Schema

Create `scripts/migrations/001_initial.sql`:

```sql
-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255),
  name VARCHAR(255),
  plan VARCHAR(50) DEFAULT 'free',
  credits INT DEFAULT 100,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Projects
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  config JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Avatars (stock + user-created)
CREATE TABLE avatars (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  type VARCHAR(50) NOT NULL,  -- stock | photo | video
  name VARCHAR(255),
  thumbnail_url TEXT,
  model_url TEXT,             -- for custom avatars
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Voices
CREATE TABLE voices (
  id VARCHAR(100) PRIMARY KEY,
  name VARCHAR(255),
  language VARCHAR(10),
  gender VARCHAR(20),
  preview_url TEXT,
  metadata JSONB DEFAULT '{}'
);

-- Video Jobs
CREATE TABLE video_jobs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  project_id UUID REFERENCES projects(id),
  status VARCHAR(50) DEFAULT 'pending',  -- pending | waiting | processing | completed | failed
  input JSONB NOT NULL,      -- avatar_id, voice_id, script, dimension, etc.
  output_url TEXT,
  output_duration_sec INT,
  error_message TEXT,
  processing_started_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_video_jobs_user_status ON video_jobs(user_id, status);
CREATE INDEX idx_video_jobs_status ON video_jobs(status);
```

Run: `psql -U postgres -d ai_video -f scripts/migrations/001_initial.sql`

### Step 1.2 — Auth API

**File: `apps/api/src/routes/auth.ts`**

```typescript
// POST /auth/register  — Create user
// POST /auth/login     — Return JWT
// GET  /auth/me        — Current user (protected)
```

Flow:
1. Register: hash password with bcrypt, insert user, return JWT
2. Login: verify password, return JWT (expires in 7d)
3. Middleware: verify JWT on protected routes, attach `user` to `req`

**File: `apps/api/src/middleware/auth.ts`**

```typescript
export const requireAuth = (req, res, next) => {
  const token = req.headers.authorization?.replace('Bearer ', '');
  if (!token) return res.status(401).json({ error: 'Unauthorized' });
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ error: 'Invalid token' });
  }
};
```

### Step 1.3 — Core API Routes (CRUD)

| Route | Method | Purpose |
|-------|--------|---------|
| `/projects` | GET, POST | List/create projects |
| `/projects/:id` | GET, PATCH, DELETE | Project CRUD |
| `/avatars` | GET | List avatars (stock + user) |
| `/avatars` | POST | Create photo avatar (upload image) |
| `/voices` | GET | List available voices |
| `/videos` | POST | Create video job |
| `/videos/:id/status` | GET | Poll job status |
| `/videos/:id/download` | GET | Get signed download URL |

Implement these in `apps/api/src/routes/` — keep logic thin, delegate to services.

### Step 1.4 — Job Queue Setup

**File: `apps/api/src/queues/video.ts`**

```typescript
import Queue from 'bull';
export const videoQueue = new Queue('video-generation', {
  redis: { host: 'localhost', port: 6379 },
  defaultJobOptions: { attempts: 2, backoff: { type: 'exponential', delay: 5000 } }
});
```

**File: `apps/api/src/services/videoService.ts`**

```typescript
// createVideoJob(userId, input) →
//   1. Insert row in video_jobs (status: pending)
//   2. videoQueue.add({ jobId, input })
//   3. Return jobId
```

### Step 1.5 — Object Storage

**File: `apps/api/src/services/storage.ts`**

```typescript
// uploadFile(key, buffer, contentType) → upload to S3/R2
// getSignedUrl(key, expiresIn) → signed URL for download
```

Use AWS SDK or R2-compatible client. Store: `avatars/{userId}/{avatarId}.jpg`, `outputs/{jobId}.mp4`.

---

## Phase 2: Video Worker (Days 6–10)

### Step 2.1 — Worker Entry Point

**File: `apps/worker/main.py`**

```python
# 1. Connect to Redis (same as Bull)
# 2. Poll for jobs from 'video-generation' queue
# 3. For each job: run pipeline(job_id, input)
# 4. Update DB: status, output_url, error_message
```

Use either:
- **Bull workers in Node**: Process jobs with `videoQueue.process(processor)`, or
- **Celery in Python**: Better for heavy ML pipelines.

### Step 2.2 — TTS Integration

**Option A: API (Recommended for MVP)**

```python
# Use ElevenLabs or OpenAI TTS
import requests
def generate_speech(text: str, voice_id: str, output_path: str):
    response = requests.post(
        "https://api.elevenlabs.io/v1/text-to-speech/" + voice_id,
        headers={"xi-api-key": API_KEY, "Content-Type": "application/json"},
        json={"text": text},
    )
    with open(output_path, "wb") as f:
        f.write(response.content)
```

**Option B: Local (XTTS)**

```bash
pip install TTS
# Use Coqui TTS / XTTS for offline multi-lingual
```

Output: `audio.wav` + optional phoneme timestamps if API supports it.

### Step 2.3 — Lip-Sync (SadTalker)

**File: `apps/worker/pipeline/lipsync.py`**

```python
# 1. Clone SadTalker: git clone https://github.com/OpenTalker/SadTalker
# 2. Run inference:
#    python inference.py --driven_audio audio.wav --source_image avatar.jpg --result_dir ./out
# 3. Output: video with lip-sync
```

Run SadTalker in Docker or on a GPU machine. Worker triggers it via subprocess or HTTP if you wrap it in a small API.

### Step 2.4 — Composition & Encoding

**File: `apps/worker/pipeline/compose.py`**

```python
import subprocess
# FFmpeg: overlay avatar video on background, add text if needed
# ffmpeg -i background.mp4 -i avatar.mp4 -filter_complex overlay -c:a copy output.mp4
# Encode to H.264, target resolution (720p/1080p)
```

### Step 2.5 — Full Pipeline

**File: `apps/worker/pipeline/run.py`**

```python
def run_pipeline(job_id: str, input: dict):
    # 1. Fetch avatar image/URL, download
    # 2. TTS: script → audio.wav
    # 3. Lip-sync: avatar + audio → talking_head.mp4
    # 4. Compose: talking_head + background → final.mp4
    # 5. Upload final.mp4 to S3, get URL
    # 6. Update video_jobs: status=completed, output_url, completed_at
```

Handle errors: set `status=failed`, `error_message=str(e)`.

---

## Phase 3: Frontend Studio (Days 11–18)

### Step 3.1 — App Structure

```
apps/studio/
├── app/
│   ├── layout.tsx
│   ├── page.tsx              # Landing / login
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   └── (dashboard)/
│       ├── layout.tsx        # Sidebar, auth check
│       ├── projects/page.tsx
│       ├── projects/new/page.tsx
│       └── projects/[id]/page.tsx   # Studio editor
├── components/
│   ├── AvatarPicker.tsx
│   ├── VoicePicker.tsx
│   ├── ScriptEditor.tsx
│   ├── VideoPreview.tsx
│   └── JobStatusPolling.tsx
└── lib/
    ├── api.ts                # API client
    └── auth.ts               # JWT storage, axios interceptors
```

### Step 3.2 — Auth Flow (Frontend)

1. Login page → POST `/auth/login` → store JWT in `localStorage` or cookie
2. Redirect to `/projects`
3. `axios` interceptor: add `Authorization: Bearer <token>` to all requests
4. On 401: redirect to login
5. Protected layout: check token, redirect if missing

### Step 3.3 — Projects List & Create

- **GET /projects** → Show cards with name, thumbnail, last modified
- **New Project** → POST `/projects` → redirect to `/projects/[id]`
- **Delete** → DELETE `/projects/:id`

### Step 3.4 — Studio Editor Page (`/projects/[id]`)

Layout:
- **Left**: Avatar picker, Voice picker, Script textarea
- **Center**: Preview area (placeholder or video when ready)
- **Right**: Scene settings (background, resolution, voice speed)

Components:
- **AvatarPicker**: GET `/avatars`, grid of images, select one
- **VoicePicker**: GET `/voices`, dropdown or list with preview play
- **ScriptEditor**: Textarea, character count, optional scene splits

### Step 3.5 — Generate & Poll

1. **Generate** button → POST `/videos` with `{ project_id, avatar_id, voice_id, script, dimension }`
2. Receive `video_id`
3. **JobStatusPolling**: Poll GET `/videos/:id/status` every 2–3 seconds
4. Show: Pending → Processing (spinner) → Completed (video player + download)
5. On completed: show video, display download link

### Step 3.6 — Video Player & Download

- Use `<video>` for preview
- Download button: open `output_url` (signed) in new tab or trigger download

---

## Phase 4: Photo Avatar & Polish (Days 19–25)

### Step 4.1 — Photo Avatar Upload

1. **Frontend**: Upload image → POST `/avatars` with `multipart/form-data`
2. **Backend**: 
   - Validate: max 10MB, image type
   - Optional: face detection (e.g. `face-api.js` or Python)
   - Store in S3: `avatars/{userId}/{avatarId}.jpg`
   - Insert into `avatars` (type: photo, user_id)
3. Return `avatar_id` for use in video generation

### Step 4.2 — Stock Avatars Seed

Create `scripts/seed_avatars.sql` or a seed script:
- Insert 10–20 stock avatars with `type=stock`, `user_id=null`, `thumbnail_url`, `model_url`
- Ensure API returns stock + user avatars for logged-in users

### Step 4.3 — Voice Seeding

- Fetch voices from ElevenLabs/OpenAI or use static list
- Seed `voices` table with `id`, `name`, `language`, `gender`, `preview_url`
- API: GET `/voices` returns all (optionally filter by language)

### Step 4.4 — Error Handling & UX

- API: Consistent error format `{ error: string, code?: string }`
- Frontend: Toast/notification on errors
- Worker: Retry failed jobs (Bull retries), log errors
- Show `error_message` in UI when job fails

### Step 4.5 — Credits & Rate Limiting

- Deduct credits on successful video (e.g. 1 credit per minute)
- Middleware: check `user.credits >= estimate` before creating job
- Rate limit: e.g. 10 requests/min per user (Redis-based)

---

## Phase 5: Deployment (Days 26–30)

### Step 5.1 — Docker

**File: `docker/Dockerfile.api`**

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY apps/api/package*.json ./
RUN npm ci --production
COPY apps/api .
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

**File: `docker/Dockerfile.worker`**

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY apps/worker/requirements.txt .
RUN pip install -r requirements.txt
# Install FFmpeg, SadTalker dependencies
COPY apps/worker .
CMD ["python", "main.py"]
```

**File: `docker/docker-compose.yml`**

```yaml
services:
  api:
    build: ../ -f docker/Dockerfile.api
    ports: ["3000:3000"]
    env_file: .env
    depends_on: [db, redis]
  worker:
    build: ../ -f docker/Dockerfile.worker
    env_file: .env
    depends_on: [api, redis]
    # deploy: resources: reservations: devices: [GPU]
  studio:
    build: ../ -f docker/Dockerfile.studio
    ports: ["3001:3000"]
  db:
    image: postgres:16
    environment: POSTGRES_DB=ai_video
    volumes: [pgdata:/var/lib/postgresql/data]
  redis:
    image: redis:7-alpine
volumes:
  pgdata:
```

### Step 5.2 — Environment Variables

**File: `.env.example`**

```
DATABASE_URL=postgresql://user:pass@localhost:5432/ai_video
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-secret
S3_BUCKET=ai-video-outputs
S3_ACCESS_KEY=...
S3_SECRET_KEY=...
S3_REGION=us-east-1
ELEVENLABS_API_KEY=...
```

### Step 5.3 — Deploy to Cloud

- **Vercel/Railway**: API + Studio
- **GPU instance (RunPod/Lambda)**: Worker with SadTalker
- **Managed DB**: Supabase, Neon, or RDS
- **Redis**: Upstash or Elasticache
- **Storage**: S3, R2, or GCS

---

## Phase 6: Advanced Features (Future)

| Feature | Steps |
|---------|-------|
| **Multi-scene** | Store scenes as array in project; worker loops over scenes, concatenates with FFmpeg |
| **Video translation** | Add STT (Whisper) → translate (Google/DeepL) → TTS in target lang → lip-sync |
| **Voice cloning** | Fine-tune TTS on sample audio; store voice_id for user |
| **Digital twin avatar** | Longer training pipeline; separate service for avatar training |
| **Teams & collaboration** | Add `teams`, `team_members`; project belongs to team; RBAC |
| **Billing** | Stripe integration; plans, usage metering, webhooks |

---

## Summary: File Creation Order

1. `scripts/migrations/001_initial.sql`
2. `apps/api/src/index.ts`, `auth.ts`, `middleware/auth.ts`
3. `apps/api/src/routes/auth.ts`, `projects.ts`, `avatars.ts`, `voices.ts`, `videos.ts`
4. `apps/api/src/services/videoService.ts`, `storage.ts`
5. `apps/api/src/queues/video.ts`
6. `apps/worker/main.py`, `pipeline/run.py`, `lipsync.py`, `compose.py`
7. `apps/studio/` — pages and components as above
8. `docker/` — Dockerfiles and docker-compose
9. `.env.example`, `README.md` with run instructions

---

## Estimated Timeline

| Phase | Duration | Deliverable |
|-------|----------|-------------|
| 0 | 1 day | Repo structure, tools |
| 1 | 4 days | Auth, API, DB, queue, storage |
| 2 | 5 days | Worker, TTS, lip-sync, pipeline |
| 3 | 8 days | Studio UI, full flow |
| 4 | 7 days | Photo avatar, seeds, polish |
| 5 | 5 days | Docker, deploy |
| **Total** | **~30 days** | **MVP live** |

Adjust based on your pace and whether you use managed TTS vs self-hosted models.
