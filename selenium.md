## 定位
driver.find_element_by_xpath('//input[@类名="kw"]')

https://www.cnblogs.com/simran/p/9234783.html

* 相对/绝对定位

相对定位 -- 以// 开头 如：//form//input[@name="phone"]

绝对定位 -- 以/ 开头，但是要从根目录开始，比较繁琐，一般不建议使用 如：/html/body/div/a

* xpath文本、模糊、逻辑定位

【文本定位】使用text()元素的text内容 如：//button[text()="登录"]

【模糊定位】使用contains() 包含函数 如：//button[contains(text(),"登录")]、//button[contains(@class,"btn")] 除了contains不是=等于




## 报错
1. ElementNotInteractableException: Message: element not interactable

原因：点击后需要时间去发现元素。

解决方法：加等待时间，time.sleep(1)



