일반적으로 사용되는 activation function들의 extrapolation 결과는 아래 그래프와 같이 error가 큰 모습을 발견할 수 있습니다.  
![](https://hulk89.github.io/resources/1CBA9348880853690D60A781ECF722BA.png)  
이는 기존의 방식에서 [-1 ~ 1]로 nomalize된 x값이 아닌 data의 경우 예측하기 어렵다는 뜻이고 이것을 보완하기 위해 기존의 output(y)에 affine 성격을 표현할 수 있는 nac layer를 더한다는게 아이디어입니다.  
저자는 처음 아이디어인 nac 모델은 사칙연산에서 덧셈과 뺄셈에 한정되어 있어 log와 exp 연산을 앞뒤로 추가한 nalu 모델을 생각하게 되었고 nalu 모델에 gait를 변수를 두어 사칙연산을 모두 대응할 수 있습니다.

아래 좋은 글 감사합니다.
- https://hulk89.github.io/machine%20learning/2018/08/08/NALU/
- http://keunwoochoi.blogspot.com/2018/08/neural-arithmetic-logic-units.html