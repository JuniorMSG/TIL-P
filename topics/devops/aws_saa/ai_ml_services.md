# AWS AI/ML 서비스 (AI/ML Services)

AWS의 AI/ML 서비스를 활용한 문서 처리 및 데이터 분석 전략을 정리한 문서이다.

---

## 1. 의료 보고서 PHI 식별

### 요구사항
- PDF 및 JPEG 형식의 의료 보고서 업로드
- 보호 대상 건강 정보(PHI, Protected Health Information) 식별
- 운영 오버헤드 최소화

### 권장 솔루션: Amazon Textract + Amazon Comprehend Medical

```
의료 보고서 → Textract (텍스트 추출) → Comprehend Medical (PHI 식별)
```

### 서비스 역할

| 서비스 | 역할 |
|--------|------|
| **Amazon Textract** | PDF, 이미지에서 텍스트 추출 |
| **Amazon Comprehend Medical** | 의료 텍스트에서 PHI 자동 식별 |

### 옵션 비교

| 옵션 | 장점 | 단점 | 적합성 |
|-----|------|------|--------|
| Python 라이브러리 | 맞춤형 가능 | 운영 오버헤드 높음 | X |
| Textract + SageMaker | 정확한 추출, 맞춤형 모델 | 모델 개발/유지 오버헤드 | X |
| **Textract + Comprehend Medical** | 완전 관리형, 최소 오버헤드 | - | **O** |
| Rekognition + Comprehend Medical | 간단한 통합 | 문서 텍스트 추출에 비최적 | X |

### Textract vs Rekognition
- **Textract**: 문서(PDF, 이미지)에서 텍스트 추출에 특화
- **Rekognition**: 이미지 인식(얼굴, 객체)에 특화, 문서 텍스트 추출 기능 제한적

### Comprehend Medical 특징
- 의료 데이터에서 PHI 식별에 특화된 관리형 서비스
- 별도의 모델 개발이나 훈련 없이 바로 사용 가능
- HIPAA 규정 준수

---

## 2. AWS AI/ML 서비스 개요

### 문서 처리 서비스

| 서비스 | 용도 |
|--------|------|
| **Textract** | 문서에서 텍스트, 테이블, 양식 추출 |
| **Comprehend** | 자연어 처리 (감정 분석, 개체 인식) |
| **Comprehend Medical** | 의료 텍스트 분석 |
| **Translate** | 다국어 번역 |
| **Transcribe** | 음성을 텍스트로 변환 |
| **Transcribe Medical** | 의료 음성 인식 |

### 이미지/비디오 분석 서비스

| 서비스 | 용도 |
|--------|------|
| **Rekognition** | 이미지/비디오 분석 (얼굴, 객체, 텍스트) |
| **Rekognition Custom Labels** | 맞춤형 이미지 분류 |

### 머신러닝 플랫폼

| 서비스 | 용도 |
|--------|------|
| **SageMaker** | 완전관리형 ML 플랫폼 (훈련, 배포) |
| **SageMaker Canvas** | 노코드 ML |

---

## 3. 실무 적용 팁

### Step Functions를 활용한 워크플로우
- Textract + Comprehend Medical 통합 시 Step Functions 활용
- 더욱 견고한 파이프라인 구축 가능

### 비용 관리
- Comprehend Medical은 처리된 문자 수에 따라 비용 부과
- 대량의 문서 처리 시 비용 모니터링 필요

### 보안 강화
- PHI 데이터 전송/저장 시 암호화 적용
- IAM 역할을 통한 최소 권한 원칙 적용
- VPC 엔드포인트로 프라이빗 네트워크 통신

---

## 핵심 영어 표현

- "Use Amazon Textract to extract text from documents and Amazon Comprehend Medical to identify PHI."
- "Both services are fully managed, requiring no model development or maintenance."
- "Protected Health Information (PHI) includes medical records, patient identifiers, and health conditions."

---

## 관련 영어 질문

- Which AWS services should I use to identify PHI in medical reports with minimal operational overhead?
- What is the difference between Amazon Textract and Amazon Rekognition for document processing?
- Is Amazon Comprehend Medical HIPAA compliant?