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

### Bixby 서비스 아키텍처
* 음성 인식과 자연어 이해 - ASR / NLU
> ASR (Automatic Speech Recognition) :  **발화**를 문자로 변환하는 기술  
**발화** : 사람이 말하는 음성 언어  
ex) 사람이 말함 -> Text : "오늘 서울 날씨 알려줘"  
* NLU (Natural Language Understanding) : 문장의 의미를 이해하는 기술  
> ex) Text : "오늘 서울 날씨 알려줘" => 의미 분석 : 오늘/서울/날씨알려줘  
* Bixby 서비스 아키텍처 (사용자 발화부터 시작하여 인식 결과가 나올 때까지)
>1. 사용자의 음성파일이 빅스비 서버에 전달 
2. 빅스비 서버에서는 ASR 모듈을 통해 사용자 음성을 문자로 변환
