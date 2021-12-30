* 추상클래스 abstract
 > 추상클래스로 선언한 클래스는 객체로 생성할 수 없다
  - ex) public abstract class Exam { ...  정의된 경우 다른 클래스에서 Exam exam = new Exam(); 객체 생성 불가

* 추상메소드
 > 상속받은 자식에서 정의할 수 있도록 메소드만 구현
  - ex) protected abstract Exam makeExam();
	protected abstract void onInput(Exam exam, int cnt);

* 인터페이스 interface
 > 메소드 정의
  - ex) int total();
 > 속성이나 객체를 정의할 수 없다
  - ex) private int kor; or Exam exam = new Exam();

* 인터페이스 상속 implements
 > 인터페이스에 정의된 메소드를 오버라이드 처리
  - ex) @Override
	public int total() {
		return 30;
	}
