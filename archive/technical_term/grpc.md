<!-- TOC -->
  * [gRPC (gRPC Remote Procedure Call)](#grpc-grpc-remote-procedure-call)
    * [📚 요약 (Summary)](#-요약-summary)
    * [🔍 심층 탐구 (In-depth Exploration)](#-심층-탐구-in-depth-exploration)
      * [1. RPC (Remote Procedure Call)란?](#1-rpc-remote-procedure-call란)
      * [2. 핵심 기술: Protocol Buffers (Protobuf)](#2-핵심-기술-protocol-buffers-protobuf)
      * [3. 핵심 기술: HTTP/2](#3-핵심-기술-http2)
      * [4. 작동 방식](#4-작동-방식)
      * [5. 주요 특징 및 기능](#5-주요-특징-및-기능)
      * [6. 사용 사례](#6-사용-사례)
      * [👍 장점 (Pros)](#-장점-pros)
      * [👎 단점 (Cons) / 고려사항](#-단점-cons--고려사항)
    * [💡 깨달은 점 (Insights)](#-깨달은-점-insights)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## gRPC (gRPC Remote Procedure Call)

### 📚 요약 (Summary)

gRPC는 Google에서 개발한 **고성능, 오픈 소스 범용 RPC(Remote Procedure Call) 프레임워크**입니다. 즉, 클라이언트 애플리케이션이 다른 머신에 있는 서버 애플리케이션의 메서드를 마치 로컬 객체인 것처럼 직접 호출할 수 있게 해주는 기술입니다.

핵심 특징은 다음과 같습니다:

1. **Protocol Buffers (Protobuf):** 인터페이스 정의 언어(IDL) 및 데이터 직렬화 형식으로 Protobuf를 사용합니다.
2. **HTTP/2:** 전송 프로토콜로 HTTP/2를 사용하여 성능과 효율성을 높입니다.

이를 통해 언어 및 플랫폼에 구애받지 않고 효율적이며 강력한 타입의 API를 구축할 수 있습니다.

### 🔍 심층 탐구 (In-depth Exploration)

#### 1. RPC (Remote Procedure Call)란?

* 네트워크로 연결된 다른 컴퓨터(원격)에 있는 함수나 프로시저를 로컬에 있는 것처럼 호출하는 기술입니다. 개발자는 복잡한 네트워크 통신 과정을 직접 다룰 필요 없이 비즈니스 로직에 집중할 수 있습니다. gRPC는 이 RPC 개념을 현대적인 기술 스택(Protobuf, HTTP/2)으로 구현한 것입니다.

#### 2. 핵심 기술: Protocol Buffers (Protobuf)

* **IDL (Interface Definition Language):** gRPC는 `.proto` 파일을 사용하여 서비스 인터페이스와 메시지 구조를 정의합니다. 어떤 메서드를 호출할 수 있고, 어떤 데이터를 주고받는지 명확하게 명세합니다.
  ```protobuf
  // 예시: .proto 파일의 일부
  syntax = "proto3";

  package example;

  // 서비스 정의: Greeter 서비스는 SayHello 메서드를 가진다.
  service Greeter {
    rpc SayHello (HelloRequest) returns (HelloReply);
  }

  // 메시지 정의: 요청 시 사용할 데이터 구조
  message HelloRequest {
    string name = 1;
  }

  // 메시지 정의: 응답 시 사용할 데이터 구조
  message HelloReply {
    string message = 1;
  }
  ```
* **데이터 직렬화 (Data Serialization):** Protobuf는 정의된 메시지 구조를 **바이너리(binary) 형식**으로 직렬화합니다. 이는 텍스트 기반 형식(JSON, XML)보다 훨씬 효율적입니다.
* **크기 감소:** 바이너리 형식은 데이터 크기가 작아 네트워크 대역폭을 절약합니다.
* **파싱 속도 향상:** 파싱 속도가 빨라 CPU 사용량을 줄입니다.
* **강력한 타입 (Strong Typing):** `.proto` 파일에 정의된 타입은 컴파일 시점에 검증되므로, 런타임 오류 가능성을 줄여줍니다.
* **스키마 진화 (Schema Evolution):** 필드 번호를 사용하여 하위 호환성을 유지하면서 스키마를 변경하기 용이합니다.

#### 3. 핵심 기술: HTTP/2

gRPC는 전송 계층으로 HTTP/1.1보다 훨씬 발전된 HTTP/2를 사용합니다.

* **다중화 (Multiplexing):** 단일 TCP 연결 상에서 여러 요청/응답을 동시에 처리할 수 있어, 연결 생성 오버헤드를 줄이고 지연 시간을 개선합니다. (Head-of-line blocking 문제 해결)
* **헤더 압축 (Header Compression - HPACK):** 반복적인 헤더 정보를 효율적으로 압축하여 전송 데이터 크기를 줄입니다.
* **서버 푸시 (Server Push):** 클라이언트가 요청하지 않아도 서버가 필요한 리소스를 미리 보낼 수 있습니다. (gRPC에서 직접적으로 많이 쓰이진 않음)
* **바이너리 프로토콜:** 텍스트 기반인 HTTP/1.1과 달리 바이너리 프레이밍을 사용하여 파싱이 효율적이고 오류 발생 가능성이 적습니다.
* **양방향 스트리밍 (Bidirectional Streaming):** 단일 연결 내에서 클라이언트와 서버가 독립적으로 메시지 스트림을 주고받을 수 있습니다. 이는 gRPC의 강력한 기능 중 하나입니다.

#### 4. 작동 방식

1. **정의:** `.proto` 파일에 서비스와 메시지를 정의합니다.
2. **코드 생성:** Protobuf 컴파일러(`protoc`)와 gRPC 플러그인을 사용하여 특정 언어(Java, Go, Python, Ruby, C++, C#, Node.js 등)에 맞는 서버 인터페이스, 클라이언트 스텁(stub), 메시지 클래스를 자동으로 생성합니다.
3. **서버 구현:** 생성된 서버 인터페이스를 상속받아 실제 비즈니스 로직을 구현합니다.
4. **클라이언트 호출:** 생성된 클라이언트 스텁을 사용하여 마치 로컬 메서드를 호출하듯 원격 서버의 메서드를 호출합니다. gRPC 라이브러리가 Protobuf 직렬화, HTTP/2 통신 등 복잡한 과정을 처리합니다.

#### 5. 주요 특징 및 기능

* **고성능 및 효율성:** Protobuf와 HTTP/2 덕분에 낮은 지연 시간과 높은 처리량을 제공하며, 네트워크 대역폭과 CPU 사용량을 절약합니다.
* **스트리밍 (Streaming):**
* **단항 RPC (Unary RPC):** 일반적인 요청-응답 (REST와 유사)
* **서버 스트리밍 RPC:** 클라이언트가 요청 하나를 보내면 서버가 여러 개의 응답 스트림을 보냄 (예: 주식 시세 업데이트)
* **클라이언트 스트리밍 RPC:** 클라이언트가 여러 개의 요청 스트림을 보내면 서버가 응답 하나를 보냄 (예: 대용량 파일 업로드)
* **양방향 스트리밍 RPC:** 클라이언트와 서버가 독립적으로 요청/응답 스트림을 주고받음 (예: 실시간 채팅)
* **언어 및 플랫폼 독립성:** 다양한 언어와 플랫폼을 지원하여 폴리글랏(polyglot) 환경에 적합합니다.
* **강력한 IDL 및 타입 시스템:** Protobuf를 통해 API 계약이 명확하고 타입 안정성이 높습니다.
* **자동 코드 생성:** 반복적인 클라이언트/서버 코드 작성을 줄여 생산성을 높입니다.
* **다양한 기능 내장:** 인증(Authentication), 부하 분산(Load Balancing), 타임아웃/데드라인(Timeout/Deadline) 설정 등 분산 시스템에 필요한 기능을 지원합니다.

#### 6. 사용 사례

* **마이크로서비스 간 통신:** 낮은 지연 시간과 높은 효율성이 중요하므로 내부 서비스 간 통신에 매우 적합합니다.
* **모바일 클라이언트와 백엔드 통신:** Protobuf의 작은 데이터 크기와 HTTP/2의 효율성은 배터리 및 네트워크 대역폭이 제한적인 모바일 환경에 유리합니다.
* **실시간 애플리케이션:** 양방향 스트리밍을 활용하여 채팅, 실시간 데이터 업데이트 등 구현에 용이합니다.
* **다국어 환경:** 여러 언어로 개발된 서비스들을 연결해야 하는 경우 효과적입니다.

#### 👍 장점 (Pros)

* **성능 및 효율성:** REST/JSON 대비 월등히 뛰어난 성능 (낮은 지연 시간, 높은 처리량, 적은 리소스 사용).
* **강력한 타입 및 명확한 계약:** Protobuf 기반의 IDL로 API 명세가 명확하고 컴파일 타임 체크 가능.
* **스트리밍 지원:** 다양한 스트리밍 시나리오를 네이티브하게 지원.
* **코드 생성:** 생산성 향상 및 보일러플레이트 코드 감소.
* **언어/플랫폼 독립성:** 다양한 환경에서 사용 가능.
* **HTTP/2 활용:** 다중화, 헤더 압축 등 HTTP/2의 이점을 최대한 활용.

#### 👎 단점 (Cons) / 고려사항

* **브라우저 지원 제한:** 웹 브라우저에서는 HTTP/2의 모든 기능을 직접 사용하기 어렵기 때문에, 일반적으로 gRPC-Web이라는 프록시/변환 계층이 필요합니다.
* **가독성:** Protobuf는 바이너리 형식이므로 사람이 직접 읽고 디버깅하기 어렵습니다 (별도 도구 필요). JSON은 텍스트 기반이라 가독성이 좋습니다.
* **학습 곡선:** REST/JSON에 비해 Protobuf, HTTP/2, 관련 도구 등 학습해야 할 내용이 더 많을 수 있습니다.
* **생태계:** REST에 비해 상대적으로 툴링이나 커뮤니티 지원이 적을 수 있습니다 (하지만 빠르게 성장 중).
* **방화벽/프록시:** 일부 환경에서는 HTTP/2 트래픽 처리에 제약이 있을 수 있습니다.

### 💡 깨달은 점 (Insights)

gRPC는 특히 **성능, 효율성, 강력한 타입 정의**가 중요한 **내부 시스템(예: 마이크로서비스 간) 통신**에 강력한 솔루션입니다. REST API가 범용성, 단순성, 캐싱 용이성 등에서 여전히 강점을 가지므로, 모든 경우에 gRPC가 정답은 아닙니다. 프로젝트의 요구사항, 통신 패턴(내부 vs 외부), 성능 목표, 팀의 기술 스택 등을 고려하여 REST와 gRPC 중 적합한 기술을 선택하는 것이 중요합니다. gRPC는
현대적인 분산 시스템 아키텍처에서 점점 더 중요한 역할을 하고 있습니다.

---

### 기억해두면 좋은 영어 표현

* **gRPC (gRPC Remote Procedure Call):** gRPC (원격 프로시저 호출)
* **RPC (Remote Procedure Call):** 원격 프로시저 호출
* **Protocol Buffers (Protobuf):** 프로토콜 버퍼
* **IDL (Interface Definition Language):** 인터페이스 정의 언어
* **Serialization / Deserialization:** 직렬화 / 역직렬화
* **Binary Format:** 바이너리 형식
* **HTTP/2:** HTTP/2
* **Multiplexing:** 다중화
* **Header Compression:** 헤더 압축
* **Streaming (Unary, Server, Client, Bidirectional):** 스트리밍 (단항, 서버, 클라이언트, 양방향)
* **Stub (Client Stub):** 스텁 (클라이언트 측 프록시 객체)
* **Code Generation:** 코드 생성
* **Microservices:** 마이크로서비스
* **Polyglot:** 다국어 (여러 프로그래밍 언어를 사용하는 환경)
* **Latency:** 지연 시간
* **Throughput:** 처리량
* **Payload:** (전송되는) 데이터 본문
* **gRPC-Web:** (브라우저에서 gRPC를 사용하기 위한 기술)

### 영어로 질문한다면?

* "Could you explain what gRPC is and how it works?"
* "What are the main advantages of using gRPC over REST?"
* "How does gRPC utilize Protocol Buffers and HTTP/2?"
* "What are the different types of streaming supported by gRPC?"
* "When is it appropriate to choose gRPC for inter-service communication?"

### 도움될 만한 정보

* **백엔드 개발 역량:** gRPC에 대한 이해는 마이크로서비스 아키텍처를 다루는 백엔드 개발자에게 중요한 역량입니다. 특히 성능이 중요한 서비스 개발 시 유용합니다.
* **분산 시스템 설계:** gRPC의 특징(스트리밍, 데드라인 전파 등)을 이해하면 더 효율적이고 안정적인 분산 시스템을 설계하는 데 도움이 됩니다.
* **기술 트렌드:** 클라우드 네이티브 환경과 마이크로서비스가 확산되면서 gRPC의 채택률이 높아지고 있습니다. 관련 기술 동향을 파악하는 것은 커리어에 도움이 됩니다.
* **다양한 언어 경험:** gRPC는 여러 언어를 지원하므로, 다양한 언어 환경에서 API를 통합해야 하는 프로젝트 경험이 있다면 gRPC 지식이 유용하게 쓰일 수 있습니다. Java, Go, Python, Node.js 등에서 gRPC 사용 경험은 좋은 자산이 될 수 있습니다.