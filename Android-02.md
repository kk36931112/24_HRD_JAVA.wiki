## Day03
## Day04
*엑티비디 전환
* Intent클래스
   * Intent intent = new Intent(FirstScreen.this, SecondScreen.class);
   * startActivity(intent);
    * int a = 10;(클래스는 = 자료형이다.)

* 바로가기: Intent.FLAG_ACTIVITY_CLEAR_TOP

* 데이터전달: putExtra("key", value);

*Application class
* 모든 Activity들은 Application에 언제든 접근 가능
* 공통된 데이터를 여기에 저장,로그인, db정보, 네트워크 소켓
  * android.app.Application Class를 상속받아서 사용한다.
  * MyApplication myApplication = (MyApplication) getApplicationContext();
  * onCreate(); onLowMemory(); onConfigurationChanged()

Getter(),Setter()