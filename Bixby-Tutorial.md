# Bixby Capsule 💊
* 빅스비 서비스를 제공하기위해 빅스비 플랫폼 서버에서 실행되는  
최소 단위의 빅스비 서버 어플리케이션
* 빅스비 서비스 개발 = 빅스비 캡슐 개발

## namespace
* example
* playground
> Bixby developers studio에서 시뮬레이션 및 디버깅 할 수 있으나 빅스비 플랫폼 서버에  
public submission 또는 private submission을 통하여 **단말에서 테스트 할 수는 없다.**
* 독특한 namespace 사용
> Bixby developer center에 'namespace + 캡슐이름' 등록

## Bixby 서비스 아키텍처 Capsule 구조
1. Bixby 서비스 아키텍처 (Client - Server 아키텍처)
2. Capsule 구조 (모델링, 비즈니스 로직, UI/UX, 트레이닝)

## 1. Bixby 서비스 아키텍처 (Client - Server 아키텍처)
* 음성 인식과 자연어 이해 - ASR / NLU
> ASR (Automatic Speech Recognition) :  **발화**를 문자로 변환하는 기술  
**발화** : 사람이 말하는 음성 언어  

ex) 사람이 말함 -> Text : "오늘 서울 날씨 알려줘"  
> NLU (Natural Language Understanding) : 문장의 의미를 이해하는 기술  

ex) Text : "오늘 서울 날씨 알려줘" => 의미 분석 : 오늘/서울/날씨알려줘  

* Bixby 서비스 아키텍처 (사용자 발화부터 시작하여 인식 결과가 나올 때까지)  
> 1. 사용자의 음성파일이 빅스비 서버에 전달 

> 2. 빅스비 서버에서는 ASR 모듈을 통해 사용자 음성을 문자로 변환  

> 3. 문자가 어떤 캡슐로 전달되어야 하는지 NLU 모듈에서 분류  
> ( 해당 발화가 어떤 의도이며 동작하기위해 필요한 값이 어떤 것이 있는지 분석 )  

> ex) 날씨캡슐, 커피캡슐, 여행캡슐, 맛집캡슐 등에서 날씨캡슐로 분류
> Intent: Get weather info (날씨 정보 알려줘), Value: Date, Location (오늘 날짜, 서울)

> 4. 실시간으로 실행절차를 나타내는 plan 그래프 생성
> plan: 결과 값을 얻기 위해 실행해야하는 일들을 순서도로 나타낸 것

> 5. 플랜 그래프에 계획된 할 일들을 실행하기위해 개발자가 구현한 자바스크립트 코드가 실행

> 6. 결과값이 서버로부터 클라이언트에게 전달  

* 플랜은 캡슐을 기반으로 생성
> 캡슐 코드를 바탕으로 동작을 실행하기 위한 계획을 효율적으로 재구성