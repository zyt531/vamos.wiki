# Matplotlib


## 以时间轴为横轴画图
```python
import matplotlib.pyplot as plt
from datetime import datetime

x=[20200514104312,20200514051453]
y=[]
xs=[datetime.strptime(str(d),'%Y%m%d%H%M%S').time() for d in x] #将字符串时间变为datetime格式
plt.figure()
plt.plot(xs,y,'o')
plt.show()

```