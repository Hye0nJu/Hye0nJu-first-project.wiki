## eclipse 프로젝트와 Github 저장소 연결

> eclipse 프로젝트의 저장소와 Github의 저장소를 "동기화" 시키는 것

1. Github 레파지토리 생성
2. Github에 올릴 eclipse의 Java project를 정한다.
3. 오른쪽 클릭 -> Team -> Share Project -> Use or creat ... 선택, 파일 선택 후 Create Repository -> Finish
4. 오른쪽 클릭 -> Team -> Add to Index 클릭
5. 오른쪽 클릭 -> Team -> Commit 클릭

* eclipse 로컬 저장소에 코드가 저장됨. commit은 local pc의 저장소에 변경된 내용을 반영하는 과정 
* Git staging의 Commit Message에는 어떤 내용이 바뀌었는지 명확하게 작성한다.

6. 오른쪽 클릭 -> Team -> Push Branch 'master' ... 클릭
7. 필요한 부분이 자동으로 추가되며 아이디, 패스워드만 입력 후 Next(Preview) -> Finish -> OK
8. Github 사이트 새로고침하면 결과를 확인할 수 있다.

* 내가 작성한 코드는 src폴더 안에서 확인할 수 있다.

9. 수정한 코드를 Github에도 반영하고 싶으면 commit and push 사용할 수 있다.