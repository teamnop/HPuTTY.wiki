1. Git 클라이언트를 설치하여 HPuTTY 프로젝트를 Clone 합니다.
2. [Visual Studio 2015 Community](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)를 설치합니다.
  1. "C++" 관련 기능을 체크하여 설치합니다
3. Perl 인터프리터가 필요한대 [Strawberry Perl](http://strawberryperl.com/) 를 추천합니다.
4. `명령 프롬프트`를 열어 HPuTTY 코드가 있는 폴더로 이동한 뒤  `perl mkfiles.pl`를 실행합니다. 출력이 아무것도 없으면 빌드 파일이 잘 생성된 것입니다.
5. Visual Studio 2015에서 HPuTTY\windows\VS2012\putty.sln 프로젝트를 로드 합니다.
  1. "VC++ 컴파일러와 라이브러리"를 업데이트 합니다.
  2. "putty" 프로젝트를 우클릭 하여 시작 프로젝트로 지정합니다.
  3. "▶ 로컬 Windows Debugger" (`F5`)를 눌러 빌드를 시작합니다.
