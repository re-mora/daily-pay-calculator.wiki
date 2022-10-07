Application
- Controller -> Service -> Domain -> DB 의 요청 처리 과정에서 발생하는 예외를 일괄 처리하는 ExceptionAdvice에
Spring의 ApplicationEvent를 이용하여 로직 처리 과정에서 개발자가 Throw한 BusinessException이 발생 하는 경우
오류 원인 파악을 위한 로깅 부로의 Event 발행

ExceptionAdvice.java
```java
    private final ApplicationEventPublisher applicationEventPublisher;

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> businessException(BusinessException exception, HttpServletRequest request) {
        applicationEventPublisher.publishEvent(ThrowsException.of(exception, request));
        ErrorCode errorCode = exception.getErrorCode();
        return ResponseEntity
            .status(errorCode.httpStatus)
            .body(ErrorResponse.of(exception, request));
    }
```

```java
@Getter
public class ThrowsException {
    private BusinessException exception;
    private HttpServletRequest Request;

    private ThrowsException(BusinessException exception, HttpServletRequest Request) {
        this.exception = exception;
        this.Request = Request;
    }

    public static ThrowsException of(BusinessException exception, HttpServletRequest Request) {
        return new ThrowsException(exception, Request);
    }
}
```

ExceptionEvenetHandler.java (@Component)
```java
    @EventListener
    @Async
    public void onExceptionEventListener(ThrowsException throwsException) {
        BusinessException exception = throwsException.getException();
        HttpServletRequest request = throwsException.getRequest();
        log.error("[method : {}, uri : {}]\n[code :{}, message : {}]\n[trace : {}]",
            request.getMethod(), request.getRequestURI(),
            exception.getErrorCodeName(), exception.getMessage(),
            getAbbreviatedExceptionStaceTrace(exception.getStackTrace())
        );
    }
```
