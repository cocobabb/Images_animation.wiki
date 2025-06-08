

# 문제
![image](https://github.com/user-attachments/assets/a804c550-d9f1-4fff-a3ca-f05643aa33c4)
전체화면 비율에서 위에서 부터 이미지 


# 해결
![image](https://github.com/user-attachments/assets/dccb0800-d896-45cc-b962-4555578428ee)
element.getBoundingClientReact 와 MouseEvent.clientX 는 좌표가 viewPort 기준 좌측 최상단을 기준으로 표시된다.
그래서 이미지 넓이의 절반을 기준으로 왼쪽과 오른쪽을 구분하기 위해서는 clientX좌표값에 이미지 좌표값을 더해서 clientX 좌표값의 기준이 viewPort 기준이 아닌 이미지 기준으로 찍히도록 설정해야 사이드 이펙트가 발생 안한다.



[참고 및 출처1](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/clientX)
[참고 및 출처2](https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect)