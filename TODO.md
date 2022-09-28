todo
## 도메인 객체 정의 -> DB 모델링

### 추가 근무 관련 도메인 객체 정의
ExtraWork, 추가 근무
- private ExtraWorkType extraWorkType
- private TimeTables timeTables

ExtraWorkType, 추가 근무 타입
- OVERTIME
- NIGHT_SHIFT

TimeTable, 추가 근무 시작/종료 시간
- private LocalTime startTime
- private LocalTime endTime

TimeTables, 추가 근무 목록 일급 컬렉션 
- private List<TimeTable> elements

야간 근무 타입이 필요한지 고민
```java
public enum NightShiftType {
    CONTINUOUS,
    NOT_CONTINUOUS,
    NONE
}

```

---
## 연관관계 설정

---
## 추가 근무 관련 함수 추상화
추가 근무 타입에 따라 전략 패턴으로 구현체를 선택 할 수 있도록 추가 근무 관련 함수를 추상화

interface ExtraWorkCalculable
- LocalTime getStartTime();
- LocalTime getEndTime();
- TimeTable getTimeTable();
- TimeTables getTImeTables(); // 연장 근무는 사용하지 않고, 야간 근무는 필요한데 추상화 대상이 되는지 고민
- int getPay();

class NightSightCalculator implements ExtraWorkCalculable
class OvertimeCalculator implements ExtraWorkCalculable
