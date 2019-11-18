https://arxiv.org/abs/1902.05772

다양한 교통 환경에서 Optimal Action 을 선택하는 모델을 학습함

### Heterogeneous Traffic
- 다양한 성격의 vehicle을 디자인하여 사용함
- Conservative, Aggressive

### V2X to Hyper-Grid Matrix (HGM) 전처리 데이터를 활용하여 학습에 사용함
- Vector Map -> Grid Matrix

### Action Space
- 5가지 행동 ( acceleration, deceleration, lane to right, lane to left, no action )

### Reward Function
- 아래 5가지를 디자인함
- Avoid any collision
- Prevent dangerous action witch may end up with a hazardous saturation
- Change lanes as little as possible
- Get higher speed
- Overtake more vehicles

#### parameters for reward
- Vmax : 80
- Vmin : 40
- Rc : -20
- Rd : -2
- Rl : -1
- Ro : 5

### Network Architechture
- dualing technic
- 3 Conv RGB and HyperGrid Streams and parameter will be shared
- concat data
- 3 FCNN to get state value and advantage value
- Q-value
- choose action