# PLAN4U

**Google OR-Tools를 활용한 하객 좌석 배치 최적화 및 웨딩 관리 서비스**

하객 관리, 모바일 청첩장 발송, 참석 여부 조사부터 좌석 배치까지 결혼식 준비에 필요한 기능을 제공합니다.

하객 간의 관계와 선호도, 테이블 수용 인원을 고려하여 좌석을 자동으로 배정하는 것이 핵심 기능입니다.

[서비스 시연 영상](https://www.youtube.com/watch?t=1766&v=3jZFHTANuRQ&feature=youtu.be)

## 좌석 배치 최적화

### 문제 정의

결혼식 좌석을 배치할 때는 테이블별 수용 인원뿐 아니라 하객 간의 관계와 착석 선호도를 고려해야 합니다.

하객 수가 증가할수록 가능한 배치 조합이 기하급수적으로 늘어나기 때문에 여러 조건을 동시에 고려한 좌석 배치를 수작업으로 구성하기는 어렵습니다.

이를 조합 최적화(Combinatorial Optimization) 문제로 정의하고 좌석 배치를 자동화했습니다.

### 기술 선택: Google OR-Tools

[Google OR-Tools](https://developers.google.com/optimization)는 Google에서 개발한 오픈소스 수리 최적화 라이브러리입니다. 물류 경로 최적화, 생산 일정 계획, 인력 및 자원 배분 등 복잡한 제약 조건을 고려해야 하는 의사결정 문제에 활용됩니다.

PLAN4U의 좌석 배치 역시 제한된 테이블과 수용 인원 내에서 하객의 선호도를 최대한 반영해야 하는 최적화 문제입니다.

이에 하객 간의 관계와 선호도를 가중치로 수치화하고, 테이블 수용 인원을 제약 조건으로 설정하여 OR-Tools 기반의 좌석 배치 모델을 구현했습니다.

### 구현 방식

1. **선호도 수집**  
   하객이 참석 여부를 응답하는 과정에서 함께 착석하고 싶은 하객을 선택합니다.

2. **관계 유형별 분류**  
   신랑과 신부를 기준으로 하객을 네 가지 관계 유형으로 분류합니다.

3. **가중치 부여**  
   하객 간의 관계를 가중치 기반의 연결 정보로 구성합니다. 직접 선택한 관계에는 2, 그 외 구성한 관계에는 1의 가중치를 부여합니다.

4. **좌석 배치 최적화**  
   가중치 정보와 테이블별 수용 인원을 OR-Tools에 전달하여 좌석 배치를 생성합니다.

### 최적화 모델

| 구분 | 내용 |
| :--- | :--- |
| 입력 데이터 | 하객 정보, 관계 유형, 착석 선호도 |
| 목적 | 높은 가중치가 부여된 관계를 우선적으로 반영 |
| 제약 조건 | 테이블별 수용 인원, 관계 유형별 그룹 |
| 최적화 방식 | 제약 조건 기반 조합 최적화 |
| 최적화 엔진 | Google OR-Tools |
| 결과 | 테이블별 하객 배정 및 좌석 배치 시각화 |

### 주요 구현

하객 간의 관계와 선호도를 가중치 기반의 데이터로 변환한 후 OR-Tools의 좌석 배치 최적화 기능을 호출합니다.

```ruby
seating = ORTools::Seating.new(
  connections: connections,
  tables: [5, 5]
)

seating.assigned_tables
```

현재 구현에서는 다음 네 가지 관계 유형별로 최적화를 수행합니다.

- 신랑 측 가족
- 신부 측 가족
- 신랑 측 친구
- 신부 측 친구

각 그룹에는 5인용 테이블 2개를 배정하도록 구성되어 있습니다.

생성된 배치 결과는 데이터베이스에 저장되며, 사용자는 화면에서 테이블을 선택하여 배정된 하객을 확인할 수 있습니다.

관련 코드

- [좌석 배치 최적화](app/controllers/guest_tables_controller.rb)
- [하객 선호도 처리](app/controllers/guest_choices_controller.rb)
- [좌석 배치 시각화](app/views/guest_tables/show.html.erb)

## 시스템 구성 및 데이터 흐름

```mermaid
flowchart TD
    subgraph INPUT["Input Data"]
        A["하객 정보<br/>관계 유형"]
        B["RSVP<br/>착석 선호도"]
        C["테이블 설정<br/>수용 인원"]
    end

    subgraph OPT["Optimization"]
        D["관계 유형별 그룹 분류"]
        E["가중치 기반 모델링<br/>선호 관계: 2 / 기타 연결: 1"]
        F["제약 조건 설정<br/>테이블별 수용 인원"]
        G["Google OR-Tools Solver"]

        D --> E
        E --> G
        F --> G
    end

    subgraph OUTPUT["Output"]
        H["배치 결과 저장<br/>PostgreSQL"]
        I["좌석 배치 시각화<br/>Interactive UI"]

        H --> I
    end

    A --> D
    B --> D
    C --> F
    G --> H

    style G fill:#dbe9e0,stroke:#789c88,color:#263e32
```

## 주요 기능

| 기능 | 설명 |
| :--- | :--- |
| 이벤트 관리 | 결혼식 일정 및 준비 사항 관리 |
| 하객 관리 | 하객 명단 일괄 등록 및 관계 유형 관리 |
| 모바일 청첩장 | 템플릿 기반 청첩장 제작 및 발송 |
| RSVP | 참석 여부 및 착석 선호도 수집 |
| 좌석 배치 최적화 | 하객 간의 관계와 선호도를 반영한 자동 배정 |
| 좌석 배치 시각화 | 테이블별 하객 배정 결과 조회 |

## 담당 역할

팀 프로젝트에서 좌석 배치 자동화 기능의 설계 및 개발을 담당했습니다.

- 하객 간의 관계와 착석 선호도를 조합 최적화 문제로 모델링
- 하객 정보 및 선호도 데이터를 가중치 기반의 최적화 입력 데이터로 변환
- 관계 유형별 그룹 분류 및 테이블 수용 인원 제약 조건 설정
- Google OR-Tools 연동 및 좌석 배치 결과 처리
- 하객의 선호도 입력부터 최적화 연산, 결과 저장 및 시각화까지 이어지는 기능 구현

## Tech Stack

| | |
| :--- | :--- |
| **Languages** | Ruby, JavaScript |
| **Application** | Ruby on Rails |
| **Optimization** | Google OR-Tools |
| **Database** | PostgreSQL |
| **Frontend** | Stimulus, Hotwire, Bootstrap |
| **Authentication** | Devise |

## Screenshots

<details open>
<summary>서비스 주요 화면</summary>

![](app/assets/images/1.jpg)

![](app/assets/images/2.jpg)

![](app/assets/images/3.jpg)

![](app/assets/images/4.jpg)

![](app/assets/images/5.jpg)

![](app/assets/images/6.jpg)

![](app/assets/images/7.jpg)

</details>

<details>
<summary>추가 화면</summary>

![](app/assets/images/1-1.png)

![](app/assets/images/1-2.png)

![](app/assets/images/1-3.png)

</details>

## 개선 방향

현재 구현은 사전에 정의된 관계 유형과 테이블 수용 인원을 기준으로 최적화를 수행합니다.

향후 다음과 같은 방향으로 확장할 수 있습니다.

- 행사 규모에 따른 테이블 수 및 수용 인원 동적 설정
- 서로 다른 관계 유형에 속한 하객 간의 선호도 반영
- 하객별 선호도 우선순위 설정
- 배치 결과의 품질 및 최적화 연산 성능 평가
