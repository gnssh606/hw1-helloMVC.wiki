1692063 이훈노 HW1 보고서

1. DoRegister.java
request 객체에서 받아온 정보를 이용하여 하나의 Customer 객체를 생성하고 해당 Customer 객체를 CustomerService에 add하였습니다.
해당 작업을 진행한 후에는 registerSuccess.jsp 페이지로 이동되도록 하였습니다.

2. registerForm.jsp
아이디, 비밀번호, 이름, 성별, 이메일을 입력받는 페이지를 작성하였습니다.
입력이 완료된 후 Register 버튼을 누르면 DoRegister.java가 작동합니다.

3. registerSuccess.jsp
DoRegister.java에서 생성된 Customer 객체의 id, password, gender, name, email 속성을 받아와 화면에 표시되도록 하였습니다.