## 定位
### 基操
driver.find_element_by_xpath('//input[@类名="kw"]')

https://www.cnblogs.com/simran/p/9234783.html

https://blog.csdn.net/qq_32189701/article/details/100176577

* 相对/绝对定位

相对定位 -- 以// 开头 如：//form//input[@name="phone"]

绝对定位 -- 以/ 开头，但是要从根目录开始，比较繁琐，一般不建议使用 如：/html/body/div/a

* xpath文本、模糊、逻辑定位

【文本定位】使用text()元素的text内容 如：//button[text()="登录"]

【模糊定位】使用contains() 包含函数 如：//button[contains(text(),"登录")]、//button[contains(@class,"btn")] 

【多条件逻辑运算符】and、or；如：//input[@name="phone" and @datatype="m"]

* 选择第几个节点

//div/p[2] 选择div下的第二个p节点 ；

//div/*[2] 选择div下第二个元素

//div/p[position()=2]--position()=2 指定第二个位置； 等价于上面的 //div/p[2]
### 附加操作
点击：click()

清空：find_element_by_xpath("/input").clear()

输入：send_keys(input_word)

获取节点信息：get_attribute('属性名')。文字：'textContent'

## 异常处理

### 报错
1. ElementNotInteractableException: Message: element not interactable

原因：点击后需要时间去发现元素。

解决方法：加等待时间，time.sleep(1)

### 显式等待
解决

