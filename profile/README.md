<div align="center">
  <h1>📈 KoSTOPnews</h1>
  <p>기업 관련 뉴스를 수집하고 AI로 감성과 주요 이슈를 분석하는 뉴스 분석 서비스</p>

  <a href="https://kostopnews-dashboard-knbacprfdssadqqngdxkuz.streamlit.app/">
    <strong>🔗 KoSTOPnews 바로가기</strong>
  </a>
</div>

<br>
<br>
<br>

## 📌 Project Overview

| 항목          | 내용                                    |
| ----------- | ------------------------------------- |
| **프로젝트명**   | KoSTOPnews                            |
| **프로젝트 유형** | 개인 프로젝트                               |
| **목표**      | 기업 관련 뉴스의 AI 기반 감성·토픽 분석과 주가 데이터 간의 연관성 분석 |
| **주요 기능**   | 뉴스 수집 · 감성 분석 · 키워드 분석 · 기간별 집계 · 시각화 |
| **초기 배포 환경**   | AWS EC2 · RDS (PostgreSQL)                         |
| **개선 배포 환경** | Oracle Cloud Infrastructure (OCI) · Render · Streamlit Community Cloud · Supabase PostgreSQL |

---

## 💡 Project Introduction

기업 관련 뉴스는 여러 매체에 분산되어 있어 필요한 기사를 직접 찾아보고, 여러 기사의 내용을 종합해 주요 이슈와 긍정·부정 흐름을 파악하는 데 많은 시간이 필요합니다.

이러한 과정을 자동화하기 위해 기업별 뉴스를 수집하고, LLM을 활용해 뉴스의 감성과 주요 키워드를 분석하여 기업별 주요 이슈와 토픽을 파악할 수 있도록 했습니다. 또한 뉴스 분석 결과를 기간별로 집계하고 주가 데이터와 결합하여 뉴스 감성 흐름과 주가 변동 간의 연관성을 분석할 수 있는 KoSTOPnews를 개발했습니다.

---

## 🎯 Goals

- 기업 관련 뉴스 수집 과정 자동화
- LLM을 활용한 뉴스 감성 및 주요 키워드 분석
- 분석 결과를 기간별로 집계하여 제공
- 뉴스 감성과 주가 데이터 간의 연관성 분석
- 분석 결과를 사용자가 쉽게 확인할 수 있도록 시각화
- 뉴스 수집부터 AI 분석 및 데이터 집계까지 반복적인 작업 자동화
- 클라우드 환경별 역할을 분리하여 안정적인 서비스 운영 및 비용 최적화
- GitHub Actions를 활용한 CI/CD 구축

---

## ✨ Main Features

### 📰 기업 뉴스 수집
- RSS를 활용한 기업별 뉴스 자동 수집
- 중복 기사 제거 및 PostgreSQL 저장
- 기업별 뉴스 데이터 관리

### 🤖 AI 뉴스 분석
- Upstage Solar LLM을 활용한 뉴스 감성 분석
- 기사별 주요 키워드 추출
- 뉴스 데이터 기반 긍정·중립·부정 분류

### 📊 기간별 분석
- 일간 / 주간 / 월간 감성 집계
- 기간별 주요 키워드 집계
- 기업별 뉴스 분석 결과 제공

### 📈 주가 및 감성 분석
- KIS Open API를 활용한 국내 주식 시세 데이터 수집
- 거래일 기준 뉴스 감성 데이터 보정
- 주가와 뉴스 감성 점수 추이 비교
- 감성 점수와 이후 주가 등락률 간의 시차 분석 (D+1, D+2, D+3)
- 3거래일 이동평균 감성 점수와 주가 비교

### ⚙️ 자동화 및 운영

**1차: AWS 기반 서비스 구축**
- Apache Airflow를 활용한 뉴스 수집 및 분석 파이프라인 자동화
- Docker 기반 서비스 컨테이너화 및 운영
- GitHub Actions를 활용한 CI/CD 구축
- AWS EC2 및 RDS를 활용한 서비스 배포

**2차: 배포 환경 개선 및 비용 최적화**
- FastAPI 서버를 Render로 이전하여 API 서버 배포 환경 개선
- Streamlit 대시보드를 Streamlit Community Cloud로 분리 배포
- Airflow를 Oracle Cloud Infrastructure(OCI) 인스턴스로 이전하여 데이터 수집 및 분석 파이프라인 운영
- Airflow 메타데이터 DB와 분석 데이터 DB 분리
  - Airflow 메타데이터 DB: 별도의 OCI 인스턴스에서 Docker 기반 PostgreSQL 운영 (Airflow 로그 및 XCom 저장)
  - 분석 데이터 DB: Supabase PostgreSQL 활용 (원본 뉴스 데이터 및 AI 분석 결과 저장)

---

## 🏗️ Architecture

- **1차 Architecture - AWS 기반 서비스 구축**
<div align="center">
  <img src="./assets/architecture.png" alt="KoSTOPnews Architecture">
</div>

<br/><br/>

- **2차 Architecture - 배포 환경 개선 및 비용 최적화**
<div align="center">
  <img src="./assets/architecture2.png" alt="KoSTOPnews Architecture2">
</div>

---

## ⚙️ Tech Stack

| Category           | Technology          |
| ------------------ | ------------------- |
| **Backend**        | FastAPI             |
| **Data Pipeline**  | Apache Airflow      |
| **Frontend**       | Streamlit           |
| **Database**       | PostgreSQL          |
| **LLM**            | Upstage Solar |
| **Infrastructure** | AWS EC2, AWS RDS, Oracle Cloud Infrastructure (OCI), Render, Streamlit Community Cloud |
| **Container**      | Docker              |
| **CI/CD**          | GitHub Actions      |
| **Web Server**     | Nginx               |

---

## 📂 Repositories

| Repository                                    | Description             |
| --------------------------------------------- | ----------------------- |
| [`kostopnews-airflow`](https://github.com/2026-KoSTOPnews/kostopnews-airflow)   | 뉴스 수집 및 AI 분석·집계 파이프라인 |
| [`kostopnews-fastapi`](https://github.com/2026-KoSTOPnews/kostopnews-fastapi)   | 뉴스 분석 결과 조회 API |
| [`kostopnews-dashboard`](https://github.com/2026-KoSTOPnews/kostopnews-dashboard) | Streamlit 기반 뉴스 분석 결과 대시보드 |

---

## 👤 Developer

| Name   | Role                          | Responsibilities                           |
| ------ | ----------------------------- | ------------------------------------------ |
| [**Boyeong-G**](https://github.com/Boyeong-G) | Backend · Infrastructure | 뉴스 수집·AI 분석, 서비스 개발 및 클라우드 배포·운영 |

