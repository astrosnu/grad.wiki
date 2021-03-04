2020년 3월 대학원생 전원회의에서는 서울대학교 천문학전공 대학원생 대표진 계정 (astrograd.snu@gmail.com)을 만들기로 하였고, 회의록 등 중요 문서는 이곳에서 관리하기로 하였다. 

해당 계정에 각 팀별 사진 등이 업로드되어 있으며 이 [링크](https://drive.google.com/drive/u/2/folders/1UhxNcWt5I88HeJAGfS4hNRt_tC7drasP)에서 누구나 접속 가능하다.

Wiki 문서에 특정 사진을 넣으려면 아래 과정을 따른다 ([이곳](https://stackoverflow.com/questions/52063556/add-image-to-github-readme-md-from-google-drive/53306767) 참고):
1. 대표진 등을 통해 구글드라이브에 사진 업로드를 요청한다. 
2. 구글 드라이브에서 해당 사진의 링크를 얻는다. (우클릭 후 링크 생성)
3. 링크 중 아래 FILE_ID부분을 복사한다:
    https://drive.google.com/file/d/<FILE_ID>/view?usp=sharing
4. 복사한 FILE_ID를 이용해서 다음과 같은 링크를 만든다:
    https://drive.google.com/uc?export=view&id=<FILE_ID>
5. Wiki에서 사용할 때는 마크다운 혹은 HTML문법을 사용할 수 있다.
    * 마크다운: ``![ALTTEXT](https://drive.google.com/uc?export=view&id=<FILE_ID>)``
    * HTML: ``<img src="https://drive.google.com/uc?export=view&id=<FILE_ID>" alt="ALTTEXT" width="300"/>``


참고: 천문학전공의 구글계정은 무료계정으로, 드라이브 용량은 15GB이다. 너무 고용량의 영상이나 사진을 잔뜩 올리진 말자.