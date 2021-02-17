## 1. 문제 인식

## 2. 개발 과제
    1. 안면인식을 통한 마스크 인식
        - 웹캠을 통해 인식한 이미지에서 마스크를 인식하는 소프트웨어
    2. 영역 감지 소프트웨어
    3. 사용환경 API
        - 별도의 설치 과정 없이 웹을 통해 소프트웨어를 사용할 수 있는 환경 조성
## 3. 소프트웨어
    1. 마스크 인식 소프트 웨어
        1. 요약
            1. Haar Feature 기반 Cascade-classifier를 이용하여 코를 인식
        2. 요
            - 코 인식
            - 정확도 향상

                관련이슈(링크)

        3. 언어

            python

        4. Main
            - 코드설명
                1. 모듈 삽입 및 객체 형성

                    ```python
                    import cv2
                    ```

                    Open CV를 사용하기 위한 cv2모듈을 삽입

                    ```python
                    xml = 'haarcascades/nose.xml'
                    nose_cascade = cv2.CascadeClassifier(xml)
                    ```

                    코 검출을 위한 Haar-Cascade 데이터를 읽어 CascadeClassifier 객체를 형성

                2. 영상 캡쳐 설정

                    ```python
                    cap = cv2.VideoCapture(0)
                    cap.set(3, 640)
                    cap.set(4, 480)
                    ```

                    영상 캡쳐를 위한 Open CV VideoCapture를 불러옴

                    디바이스 지정 후 화면 크기 설정

                3. 코 인식 및 출력

                    Esc키를 누를 때까지 지속

                    ```python
                    while True:
                        ret, frame = cap.read()
                        frame = cv2.flip(frame, 1)
                        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
                    ```

                    촬영한 영상의 프레임을 읽음.

                    읽은 프레임을 좌우반전하고 회색조로 전환

                     

                    ```python
                    noses = nose_cascade.detectMultiScale(gray, 1.05, 5)
                    ```

                    전환한 프레임 이미지 내에서 코를 검출하여 좌표를 튜플 형태로 noses리스트에 저장

                    ```python
                        if len(noses):
                            print("Non-Mask Face Detected! Count:", len(noses))
                        else:
                            print("Non-Mask Face Undetected")

                        if len(noses):
                            for (x, y, w, h) in noses:
                                cv2.rectangle(frame, (x, y), (x + w, y + h), (255, 0, 0), 2)

                    		cv2.imshow('result', frame)
                    ```

                    noses 리스트에 값이 존재하면 "Non-Mask Face Detected! Count:(감지된 코의 개수)"를 출력하고, frame에 감지된 코를 표시하는 박스 표시

                    코가 감지되지 않았다면 "Non-Mask Face Undetected" 출력.

                    박스가 표시된 이미지를 출력

                    ```python
                        k = cv2.waitKey(30) & 0xff
                        if k == 27:  # Press Esc to terminate
                            break

                    cap.release()
                    cv2.destroyAllWindows()
                    ```

                    키입력을 대기 

        5. Function
            - 목적
            - Input
            - Return
        6. 작동 화면
    2. API
        1. 언어
        2. Main
        3. Function
4. 개발과정
    1. 
    2. 
5. 사용방법
6. 확장성