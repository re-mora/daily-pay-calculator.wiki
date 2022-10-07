Application
- Controller -> Service -> Domain -> DB 의 요청 처리 과정에서 발생하는 예외를 일괄 처리하는 ExceptionAdvice에
Spring의 ApplicationEvent를 이용하여 로직 처리 과정에서 개발자가 Throw한 BusinessException이 발생 하는 경우
오류 원인 파악을 위한 로깅 부로의 Event 발행