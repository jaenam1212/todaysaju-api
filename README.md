# 오늘의 사주 (Today's Saju)

사용자의 생년월일, 태어난 시간, 성별을 입력받아 AI 기반 사주 운세를 제공하는 웹 애플리케이션입니다.

## 📋 기능

- 사용자 정보 입력 (생년월일, 태어난 시간, 성별)
- OpenAI GPT를 활용한 개인화된 사주 운세 생성
- 일일 AI API 사용량 제한 (10회)
- 사용량 초과 시 랜덤 운세 제공
- Supabase를 통한 데이터 저장 및 사용량 추적
- 반응형 웹 디자인

## 🛠 기술 스택

### Frontend
- **Next.js 15** - React 프레임워크
- **TypeScript** - 타입 안정성
- **Tailwind CSS** - 스타일링
- **Vercel** - 배포

### Backend
- **NestJS** - Node.js 백엔드 프레임워크
- **TypeScript** - 타입 안정성
- **OpenAI API** - AI 운세 생성
- **Supabase** - 데이터베이스
- **Railway** - 배포

## 🚀 설치 및 실행

### 1. 저장소 클론
```bash
git clone <repository-url>
cd todyasaju
```

### 2. 프론트엔드 설정
```bash
cd todya_saju
pnpm install
pnpm run dev
```

### 3. 백엔드 설정
```bash
cd ../todya_saju_api
pnpm install

# 환경변수 설정
cp .env.example .env
# .env 파일에 필요한 환경변수들을 설정하세요

pnpm run start:dev
```

## ⚙️ 환경변수 설정

### 백엔드 (.env)
```
# OpenAI API Key
OPENAI_API_KEY=your_openai_api_key_here

# Supabase Configuration
SUPABASE_URL=your_supabase_url_here
SUPABASE_ANON_KEY=your_supabase_anon_key_here

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:3000

# Port
PORT=3001
```

### 프론트엔드 (.env.local)
```
NEXT_PUBLIC_API_URL=http://localhost:3001
```

## 🗃️ 데이터베이스 설정

1. Supabase 프로젝트 생성
2. `supabase-schema.sql` 파일의 내용을 Supabase SQL 에디터에서 실행
3. 환경변수에 Supabase URL과 ANON KEY 설정

## 📦 배포

### 프론트엔드 (Vercel)
1. GitHub에 코드 푸시
2. Vercel에서 `todya_saju` 폴더 연결
3. 환경변수 `NEXT_PUBLIC_API_URL` 설정

### 백엔드 (Railway)
1. Railway에서 새 프로젝트 생성
2. `todya_saju_api` 폴더 연결
3. 모든 환경변수 설정

## 🎯 사용 방법

1. 웹사이트 접속
2. 생년월일, 태어난 시간, 성별 입력
3. "오늘의 운세 보기" 버튼 클릭
4. AI가 생성한 개인화된 운세 확인

## 📊 사용량 제한

- 하루 최대 10회 AI 운세 생성
- 제한 초과 시 미리 준비된 랜덤 운세 제공
- 자정(UTC)에 사용량 초기화

## 🔧 개발

### 프론트엔드 개발 서버
```bash
cd todya_saju
pnpm run dev
```

### 백엔드 개발 서버
```bash
cd todya_saju_api
pnpm run start:dev
```

### 빌드
```bash
# 프론트엔드
cd todya_saju
pnpm run build

# 백엔드
cd todya_saju_api
pnpm run build
```

## 📝 라이센스

이 프로젝트는 MIT 라이센스 하에 배포됩니다."# todaysaju-api" 
