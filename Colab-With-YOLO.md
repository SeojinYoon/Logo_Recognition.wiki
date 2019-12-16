GPU가 없음을 가정하고, Google의 GPU를 사용할수 있는 툴인 Colab을 사용함

Colab 사이트: https://colab.research.google.com/notebooks/welcome.ipynb

[COLAB]

스펙
* 12GB RAM GPU

주의사항
* Runtime 제한- 12시간
* 90분동안 아무런 입력이 없으면 런타임 초기화

Runtime 제한을 피하는 방법
* 크롬 개발자 모드(F12)로 들어가서 자바스크립트 코드를 작성해 1분마다 브라우저에 입력을 주는 코드 작성
* 1시간 마다 weight 파일을 백업하는 자바스크립트 코드 작성

[YOLO]

Colab을 통한 YOLO 활용 관련, 참고사이트
* http://blog.ibanyez.info/blogs/coding/20190410-run-a-google-colab-notebook-to-train-yolov3-using-darknet-in/
* https://colab.research.google.com/drive/1lTGZsfMaGUpBG4inDIQwIJVW476ibXk_

Network 파일 구성(.cfg file) 관련, 참고사이트
* https://www.tejashwi.io/training-yolov3-using-custom-dataset-on-google-colab/
* https://eehoeskrap.tistory.com/370

GPU 사용을 위한 Makefile 수정 가이드
* https://www.popit.kr/yolo-darknet-%EA%B5%AC%EC%84%B1-%EB%B0%8F-%EC%84%A4%EC%B9%98-%EC%82%AC%EC%9A%A9%EB%B0%A9%EB%B2%95/



