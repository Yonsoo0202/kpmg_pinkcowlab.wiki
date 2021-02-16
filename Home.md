Welcome to the kpmg_pinkcowlab wiki!
1. 개발 과제
    1. 안면인식을 통한 마스크 인식
        - 웹캠을 통해 인식한 이미지에서 마스크를 인식하는 소프트웨어
    2. 영역 감지 소프트웨어
    3. 사용환경 API
        - 별도의 설치 과정 없이 웹을 통해 소프트웨어를 사용할 수 있는 환경 조성
2. 소프트웨어
    1. 마스크 인식 소프트 웨어
        1. 과제
        2. 언어

            python

        3. Main
            - 선언

                ```python
                import cv2

                xml = 'haarcascades/nose.xml'
                nose_cascade = cv2.CascadeClassifier(xml)

                cap = cv2.VideoCapture(0)
                cap.set(3, 640)
                cap.set(4, 480)
                ```

                - 모듈

                    cv2

            - 

                ```python
                while True:
                    ret, frame = cap.read()
                    frame = cv2.flip(frame, 1)
                    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

                    noses = nose_cascade.detectMultiScale(gray, 1.05, 5)
                    if len(noses):
                        print("Non-Mask Face Detected! Count:", len(noses))
                    else:
                        print("Non-Mask Face Undetected")
                ```

                ```python

                    if len(noses):
                        for (x, y, w, h) in noses:
                            cv2.rectangle(frame, (x, y), (x + w, y + h), (255, 0, 0), 2)

                    cv2.imshow('result', frame)

                    k = cv2.waitKey(30) & 0xff
                    if k == 27:  # Press Esc to terminate
                        break

                cap.release()
                cv2.destroyAllWindows()
                ```

        4. Function
            - 목적
            - Input
            - Return
        5. 작동 화면
    2. API
        1. 언어
        2. Main
        3. Function
3. 개발과정
    1. Issue
    2.