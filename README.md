# 🌾 Data Matica: 노지 농업 특화 AI 챗봇 실험 노트북

본 노트북은 **KETI(한국전자기술연구원)**의 **전북·전남 노지 스마트 농업 AI 고도화 사업** 중  
**노지 농업 특화형 AI 챗봇 서비스 구축을 위한 실험 기록용**으로 작성되었습니다.

## 📌 프로젝트 개요

- **프로젝트명**: Data Matica – 노지 농업 AI 챗봇 R&D
- **주관기관**: 한국전자기술연구원 (KETI)
- **참여지역**: 전북·전남 지역 농업 고도화 사업 일환
- **목표**: 노지 농업 종사자들을 위한 **전문 챗봇 기반 질의응답 시스템** 구축

## 🧪 실험 목적

본 노트북은 다음과 같은 실험 내용을 포함합니다:

- 오픈소스 LLM 기반 모델 (`Qwen`, `Gemma`, `Mistral`, `LLaMA` 등) 비교
- LangChain, vLLM, FastAPI 기반 **챗봇 응답 파이프라인 설계**
- 벡터 검색 기반 문서 질의응답 (RAG) 구현
- 농업 데이터셋 기반 **한국어 QA 응답 품질 검증**
- 한국어 외 언어(중국어 등) 혼입 출력 필터링 실험

## ⚙️ 기술 스택

| 구성 요소 | 내용 |
|-----------|------|
| 언어 모델 | Qwen2.5, Gemma, KoAlpaca, LLaMA3, Mistral 등 |
| 백엔드    | FastAPI, vLLM, Docker |
| 벡터 검색 | FAISS, pgvector, MeiliSearch |
| 파이프라인 | LangChain, SentenceTransformer |

## 📂 디렉토리 구조

```bash
notebook/
├── .ipynb_checkpoints/              # Jupyter 자동 백업 폴더
├── .Trash-0/                        # 휴지통 (시스템 자동 생성)
│   ├── files/                       # 삭제된 파일
│   └── info/                        # 삭제된 파일 메타정보
├── Qwen-2.5-ko-instruct/           # Qwen 2.5 한국어 instruct 실험 디렉토리
│   └── .cache/
│       └── huggingface/download/   # Qwen 모델 캐시
├── raw_pdfs/                       # 수집된 원본 PDF 문서
│   └── .ipynb_checkpoints/         # Jupyter 체크포인트
├── split_pdfs/                     # 문서 분할 결과 저장소 (RAG 용 chunk 단위)
│   └── .ipynb_checkpoints/         # Jupyter 체크포인트

```