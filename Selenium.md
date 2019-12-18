**1) List out different types of locators?**
* By.id()
* By.name() 
* By.tagName()
* By.className() 
* By.linkText() 
* By.partialLinkText()
* By.xpath
* By.cssSelector()
Ex: By.xpath("//td[contains(text(),'" + account + "')]/ancestor::span[@class='comp-DataTable'] /../../following-sibling::span//span[@class='comp-DataTable'] //tr[contains(@onmouseout,'_doRollover')]/td[2]"));

Ex: cssSelector:
<div id="container" style="background-color: transparent;">
1) id > **div#container**

<section class="sliderspace", style="background-color: rgb(255,255,255);">
2) class > **section.sliderspace**

<a class="menu-link main-menu-link" href="http://www.xyz.com/expertise/">
3) `a.menu-link.main-menu-link`

<ul id="menu-topnav" class="menu" style="background-color: transparent;">
4)start-with ==^, `ul[id^='menu-top']`

<li id="menu-item-2533" class="menu-item menu-item-type-custom menu-item-object-custom menu-item-2533" style="background-color: transparent;">
5) end-with==$, `li[id$='item-2533']`

6)contain=*, `li[class*='object-custom']`


**Explain the different exceptions in Selenium WebDriver.**

* TimeoutException: 
* NoSuchElementException: when an element with given attributes is not found on the web page
* ElementNotVisibleException: when the element is present in DOM (Document Object Model), but not visible on the web page
* StaleElementException: when the element is either deleted or no longer attached to the DOM, stale mean old.
* NoSuchWindowException: switching to an invalid pop-up window
* WebDriverException:
* NoAlertPresentException:
* IllegalStateException: root cause not specified the path of the driver with the system property


**Q) how to handle pop-up alert in selenium?**

`button.click();`
`WebDriverWait wait = new WebDriverWait(driver, 5);`
`Alert alert = wait.until(ExpectedConditions.alertIsPresent());`
`alert.accept();`

**Selenium Grid:**

`java -Dwebdriver.gecko.driver="C:\geckodriver.exe" -jar selenium-server-standalone-3.4.0.jar -role webdriver -hub http://192.168.1.3:4444/grid/register -port 5566`

**Enter text without SendKeys.**

`WebElement name=driver.findElement(By.name("username"));`
`((JavascriptExecutor)driver).executeAsyncScript("arguments[0].value='admin'",name);`

`driver.get("http://www.qajudge.com/");`
`WebElement cssValue= driver.findElement(By.xpath(".//*[@id='s']"));`
`JavascriptExecutor jse = (JavascriptExecutor) driver;`
`jse.executeScript("document.getElementById('s').value='Virender Testing' ");`

`JavascriptExecutor myExecutor = ((JavascriptExecutor) driver);`
`myExecutor.executeScript("document.getElementsByName('q')[0].value='Kirtesh'");`

`WebElement searchbox = driver.findElement(By.xpath("//input[@name='q']"));`
`JavascriptExecutor myExecutor = ((JavascriptExecutor) driver);`
`myExecutor.executeScript("arguments[0].value='Kirtesh';", searchbox);`
`driver.quit();`
