todo
## 도메인 객체 정의 -> DB 모델링
ExtraWork, 추가 근무
- private ExtraWorkType extraWorkType;
- private TimeTables timeTables;
## 연관관계 설정
##추가 근무 관련 함수 추상화
interface ExtraWorkCalculable
- LocalTime getStartTime();
- LocalTime getEndTime();
- TimeTable getTimeTable();
- TimeTables getTImeTables(); // 연장 근무는 노 필요, 야간 근무는 필요한데 추상화 대상이 되는건가
- int getPay();


class implements ExtraWorkCalculable
