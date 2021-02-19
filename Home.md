Welcome to the kpmg_pinkcowlab wiki!

1. 문제 인식

    깜깜 감염자 수에 대한 통계 > 심각하다.

    깜깜이 감염자들이 대부분 대중교통을 통해서 감염되었을 것이다. (전문가의 의견)

    다른 감염 경로에 비해 대중교통 내의 감염은 지역과 지역간의 전염을 가능하게 한다.(심각하다.)

    대중교통 중 지하철의 경우 특정 시간에 과하게 사람들이 밀집될 수 밖에 없다. 사회적 거리 두기가 어렵다. 따라서 마스크를 착용하는 것이 굉장히 중요한데,

    현재 마스크를 착용하지 않은 사람들 때문에 대중교통 내의 감염이 계속되고 있다. >> 마감을 통해 이러한 문제를 해결하고자 했다.

2. 개발 과제
    1. 안면인식을 통한 마스크 인식
        - 웹캠을 통해 인식한 이미지에서 마스크를 인식하는 소프트웨어
    2. 영역 감지 소프트웨어
    3. 사용환경 API
        - 별도의 설치 과정 없이 웹을 통해 소프트웨어를 사용할 수 있는 환경 조성

3. 소프트웨어
    1. 마스크 인식 소프트 웨어
        1. 요약
            1. Haar Feature 기반 Cascade-classifier를 이용하여 코를 인식
        2. 과제
            - 코 인식
            - 정확도 향상

                관련이슈(링크)

        3. 언어

            python

        4. Function
            1. find_frontalfaces(frame)

                ```python
                def find_frontalfaces(frame):
                    face_xml = '../core/haarcascades/haarcascade_frontalface_default.xml'
                    face_cascade = cv2.CascadeClassifier(face_xml)
                    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
                    result = face_cascade.detectMultiScale(gray, 1.05, 5)
                		return result
                ```

                frame을 입력하면 Haar-Cascade Classifier을 이용하여  frame 내의 얼굴을 식별하여 인식한 얼굴의 좌표값을 반환

            2. find_noses(frame)

                ```python
                def find_noses(frame):
                    nose_xml = '../core/haarcascades/nose.xml'
                    nose_cascade = cv2.CascadeClassifier(nose_xml)
                    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
                    result = nose_cascade.detectMultiScale(gray, 1.05, 5)
                    return result
                ```

                frame을 입력하면 Haar-Cascade Classifier을 이용하여  frame 내의 코를 식별하여 인식한 얼굴의 좌표값을 반환

            3. inside(outer_rect, inner_rect)

                ```python
                def inside(outer_rect, inner_rect):
                    out_x, out_y, out_w, out_h = outer_rect
                    inn_x, inn_y, inn_w, inn_h = inner_rect
                    if out_x < inn_x and \
                        inn_x + inn_w < out_x + out_w and \
                        out_y < inn_y and \
                        inn_y + inn_h < out_y + out_h:
                        return True
                    return False
                ```

                입력한 inner_rect의 좌표가 outer_rect의 좌표 영역 내에 있다면 True를, 아니라면 False를 반환

            4. range_limit(face)

                ```python
                def range_limit(face):
                    x, y, h, w = face
                    return x, y + h * 0.3, h * 0.7, w
                ```

                얼굴 내에서 코가 존재할 수 있는 영역의 좌표를 계산하여 출력

        5. Code
            - Old
            - Updated
        6. 작동 화면
    2. API
        1. 언어
        2. Main
        3. Function
4. 개발과정
    1. 
    2. 개발 과정에서 발생한 ISSUE 등
5. 사용방법
6. 기술적인 이점
7. 기대 효과
8. 확장성
9. 상업적 활용 방법