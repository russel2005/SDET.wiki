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
`<div id="container" style="background-color: transparent;">`
* 1) id > `div#container`

`<section class="sliderspace", style="background-color: rgb(255,255,255);">`
* 2) class > `section.sliderspace`

`<a class="menu-link main-menu-link" href="http://www.xyz.com/expertise/">`
* 3) `a.menu-link.main-menu-link`

`<ul id="menu-topnav" class="menu" style="background-color: transparent;">`
* 4)start-with ==^, `ul[id^='menu-top']`

`<li id="menu-item-2533" class="menu-item menu-item-type-custom menu-item-object-custom menu-item-2533" style="background-color: transparent;">`

* 5) end-with==$, `li[id$='item-2533']`

* 6)contain=*, `li[class*='object-custom']`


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

* `button.click();`
* `WebDriverWait wait = new WebDriverWait(driver, 5);`
* `Alert alert = wait.until(ExpectedConditions.alertIsPresent());`
* `alert.accept();`

**Selenium Grid:**

`java -Dwebdriver.gecko.driver="C:\geckodriver.exe" -jar selenium-server-standalone-3.4.0.jar -role webdriver -hub http://192.168.1.3:4444/grid/register -port 5566`

**Enter text without SendKeys.**

* `WebElement name=driver.findElement(By.name("username"));`
* `((JavascriptExecutor)driver).executeAsyncScript("arguments[0].value='admin'",name);`

* `driver.get("http://www.qajudge.com/");`
* `WebElement cssValue= driver.findElement(By.xpath(".//*[@id='s']"));`
* `JavascriptExecutor jse = (JavascriptExecutor) driver;`
* `jse.executeScript("document.getElementById('s').value='Virender Testing' ");`

* `JavascriptExecutor myExecutor = ((JavascriptExecutor) driver);`
* `myExecutor.executeScript("document.getElementsByName('q')[0].value='Kirtesh'");`

* `WebElement searchbox = driver.findElement(By.xpath("//input[@name='q']"));`
* `JavascriptExecutor myExecutor = ((JavascriptExecutor) driver);`
* `myExecutor.executeScript("arguments[0].value='Kirtesh';", searchbox);`
* `driver.quit();`

### Advanced Selenium Questions:
### 1)	What is FluentWait in selenium?
// Waiting 30 seconds for an element to be present on the page, checking
   // for its presence once every 5 seconds. 
* ` Wait<WebDriver> wait = new FluentWait<WebDriver>(driver)`
*        `.withTimeout(30, SECONDS)`
*        `.pollingEvery(5, SECONDS)`
*        `.ignoring(NoSuchElementException.class);`
*    `WebElement foo = wait.until(new Function<WebDriver, WebElement>() {`
*      `public WebElement apply(WebDriver driver) {`
*        `return driver.findElement(By.id("foo"));`
*      `}`
*    `});`
// throwing an “ElementNotVisibleException”

### 2)	What is ImplicitWait vs ExplicitWait ?
* **ImplicitWait:** WebDriver to wait for a certain amount of time before it throws timeout exception. Applied to all the elements in the script. Wait for pulling the DOM.
driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);

* **ExplicitWait:** WebDriverWait is applied on a certain element with defined expected condition and time.
Explicit wait will overwrite the implicit wait where ever explicit wait is applied. So, Explicit Wait gets first preference then Implicit Wait.
* `WebDriverWait wait = new WebDriverWait(driver, 20);`
* `WebElement ele = wait.until(ExpectedConditions.visibilityOfElementLocated(By.xpath(“”)));`
* `Ecpected cConditions can be used in:`
* `alertIsPresent()`
* `elementSelectionStateToBe()`
* `elementToBeClickable()`
* `elementToBeSelected()`
* `frameToBeAvaliableAndSwitchToIt()`
* `invisibilityOfTheElementLocated()`
* `invisibilityOfElementWithText()`
* `presenceOfAllElementsLocatedBy()`
* `presenceOfElementLocated()`
* `textToBePresentInElement()`
* `textToBePresentInElementLocated()`
* `textToBePresentInElementValue()`
* `titleIs()`
* `titleContains()`
* `visibilityOf()`
* `visibilityOfAllElements()`
* `visibilityOfAllElementsLocatedBy()`
* `visibilityOfElementLocated()`
### 3)	How would you scroll down the page using JavaScript?
`((JavascriptExecutor) driver).executeScript("window.scrollBy(0,750)");`

### 4)	How to scroll down to a particular element? 
We can use the function scrollIntoView(). Example:
`((JavascriptExecutor) driver).executeScript("arguments[0].scrollIntoView();" , element);`

### 5)	Is the FirefoxDriver a Class or an Interface?
FirefoxDriver is a Java class, and it implements the WebDriver interface.
### 6)	How will you use Selenium to upload a file?
* `element = driver.find_element_by_id("fileUpload")`
* `element.send_keys("C:\myfile.txt")`
### 7)	What is the difference between getwindowhandles() and getwindowhandle()?
* **getwindowhandles():** used to get the address of all open browsers, and its return type is Set<String>
* **getwindowhandle():** used to get the address of current browser where the control is, and return type string.
* `Set<String> handle= driver.getWindowHandles();`
*    `for (String handle : driver.getWindowHandles()) {`
*      `driver.switchTo().window(handle);`
* `}`

### 8)	How do I handle a frame in WebDriver?
iframe by ID
* `driver.switchTo().frame(“ID of the frame“);`
**Locating iframe using tagName**
`driver.switchTo().frame(driver.findElements(By.tagName(“iframe”).get(0));`
**frame(index)**
`driver.switchTo().frame(0);`
**frame(“Name of the Frame”)**
`driver.switchTo().frame(“name of the frame”);`
**Select Parent Window**
`driver.switchTo().defaultContent();`

### 9)	How to input text in the text box without calling the sendKeys()?
* `JavascriptExecutor JS = (JavascriptExecutor)webdriver;`
* `JS.executeScript("document.getElementById('User').value='user007");`
* `JS.executeScript("document.getElementById('Pass').value='passwd");`
### 10)	How to delete cookies in Selenium?
`driver.manage().deleteAllCookies();`
### 11)	How to get an attribute value using Selenium WebDriver?
`<input name="nameSelenium" value="Selenium">Software Testing</input>`
`String attVal = driver.findElement(By.name("nameSelenium")).getAttribute("classname");`
### 12)	How to submit a form using Selenium WebDriver?
`driver.findElement(By.id("form_1")).submit();`
or
`driver.findElement(By.xpath("xpath")).sendKeys(Keys.ENTER);`
### 13)	How to fetch the current page URL in Selenium?
`driver.getCurrentUrl();`
### 14)	Difference between driver.findElement() vs driver.findElements()?
* findElement(): returns a single WebElement.
* findElements(): `List<WebElement> ele = driver.findElements(By.id(“id”));` //returns list of WebElements.

### 15)	How to find whether an element is displayed on the web page?
These web elements can be buttons, drop boxes, checkboxes, radio buttons, labels etc.
* `boolean elePresent = driver.findElement(By.xpath("xpath")).isDisplayed();`
* `boolean eleSelected= driver.findElement(By.xpath("xpath")).isSelected();`
* `boolean eleEnabled= driver.findElement(By.xpath("xpath")).isEnabled();`

### 16)	How to select a value in a dropdown?
WebElement myDropdownElement = driver.findElement(By.name("dropdown"));
* `Select dropdown = new Select(myDropdownElement);`
* `dropdown.selectByVisibleText(“Text”);`
* `dropdown.selectByIndex(Index);`
* `dropdown.selectByValue(“Value”);`

### 17)	How to mouse hover or double click on a web element using WebDriver?
* `WebElement ele = driver.findElement(By.xpath("xpath"));`
//Create object 'action' of an Actions class
* `Actions action = new Actions(driver);`
//Mouseover on an element
* `action.moveToElement(ele).perform();`
//double click
* `action.doubleClick(webElement);`
//right click
* `action.contextClick(ele).perform();`

### 18)	How element do Drag and Drop in Selenium?

* `WebElement From=driver.findElement(By.xpath("//*[@id='credit2']/a"));`
* `WebElement To=driver.findElement(By.xpath("//*[@id='bank']/li"));`
* `Actions act = new Actions(driver);`
//Dragged and dropped.		
* `act.dragAndDrop(From, To).build().perform();`
### 19)	To get a handle to the open alert:
* `Alert alert = driver.switchTo().alert();`
* `alert.accept();`
* `alert.dismiss();`
* `alert.getText();`
* `alert.sendkeys(String stringToSend);`


### 20)	How to handle hidden elements in Selenium WebDriver?
* `(JavascriptExecutor(driver)).executeScript("document.getElementsByClassName(Elementloc).click();");`


### 21)	How you can take a screenshots in selenium? TakeScreenshot is class or interface?
Selenium provides an out-of-the-box capability called TakeScreenShot interface. This interface provides a method known as getScreenshotAs which helps to capture the screenshot and store it in the desired location.
* `File scrFile = ((TakeScreenshot)driver).getScreenshotAs(outputType.FILE);`
* `FileUtils.copyFile(srcFile, new File(“location/error.png”));`

### 22)	What is a hub in Selenium Grid?
* A hub is a server or a central point that controls the test executions on different machines.
# 1)	Setup HUB or run, 
* `java -jar selenium-server-standalone-2.53.0.jar -role hub   > default port will be 4444`
* `java -jar selenium-server-standalone-2.53.0.jar -role hub -port 8888 > port user defined`

### 23)	What is a node in Selenium Grid?
* Node is the machine which is attached to the hub. There can be multiple nodes in Selenium Grid
# 2)	Setup the first Node and register it to the Hub just created. We name it as N1. They are all located in localhost.
* `java -jar selenium-server-standalone-2.53.0.jar -role node -hub ttp://localhost:8888/grid/register`
# 3)	Setup the second Node and register it to the Hub just created. We name it as N2. They are all located in localhost also. N2 will listen on port 6666, and execute google chrome only.
* `java -jar selenium-server-standalone-2.53.0.jar -role node -hub http://localhost:8888/grid/register -port 6666 -Dwebdriver.chrome.driver=C:\WorkSpace\chromedriver.exe -browser browserName=chrome, maxInstances=5, platform=VISTA`

### Register selenium grid node1
* `java -jar selenium-server-standalone-2.52.0.jar -role node -Dwebdriver.ie.driver= "D:/IEDriverServer.exe" -Dwebdriver.chrome.driver="D:/chromedriver.exe" -hub http://localhost:4444/grid/register -port 5566 -browser browserName=firefox, maxInstances=2 -browser browserName=chrome,maxInstances=2 -maxSession 2`
### Register selenium grid node2
* `java -jar selenium-server-standalone-2.52.0.jar -role node -Dwebdriver.ie.driver= "D:/IEDriverServer.exe" -Dwebdriver.chrome.driver="D:/chromedriver.exe" -hub http://localhost:4444/grid/register -port 5567 -browser browserName=firefox, maxInstances=2 -browser browserName=chrome,maxInstances=2 -maxSession 2`

### 24)	How to take screenshot with AShot 1.5.4 jar ?
// screen will be scrolled and captured
* `Screenshot screenshot = new AShot().shootingStrategy(ShootingStrategies.viewportPasting(100)).takeScreenshot(driver);`

// To save the screenshot in desired location
* `ImageIO.write(screenshot.getImage(), "PNG",  new File(System.getProperty("user.dir") + `
*                          `"\\screenshots\\fullpagescrn.png"));`

### 25)	What Are The Different Network Protocols That Selenium Supports? Also, How Will You Handle Them In Selenium?
two most commonly used network protocols is HTTP and HTTPS.
* `public void login(String username, String password){`
*     `WebDriver driver = new ChromeDriver();`
*     `String URL = "http://" + username + ":" + password + "@" + "website link";`
*     `driver.get(URL);`    
* `}`
* **Using selenium’s profile:**
* FirefoxProfile FF = new FirefoxProfile();
* FF.setPreference("network.http.phishy-userpass-length", 255);
* driver = new FirefoxDriver(FF);
* driver.get("http://user:pass@www.targetsite.com/");
**Handle SSL in chrome with DesiredCapabilities instance:**
* DesiredCapabilities set_ssl = DesiredCapabilities.chrome();
* set_ssl.setCapability (CapabilityType.ACCEPT_SSL_CERTS, true);
* WebDriver driver = new ChromeDriver (set_ssl);
### 26)	How to find broken link?
https://www.softwaretestingmaterial.com/broken-links-using-selenium/
WebDriver commands and reads the status of each href link with the help of HttpURLConnection class.
* `List<WebElement> links = driver.findElements(By.tagName(“a”));`
* `for(int i=0; i<links.size(); i++){`
* `WebElement ele = links.get(i);`
* `String url = ele.getAttribute(“href”);`
* `verifyLink(url);`  
* `public static void verifyLink(String urlLink){`
* `try{`
* 	`URL link = new URL(urlLink);`
* 	`HttpURLConnection httpConn = (HttpURLConnection)link.openConnection();`
* `httpConn.setConnectioTimeout(2000);`
* `httpConn.connect();`
* `if(httpConn.getResponseCode() == 200){ syso(urlLink + httpConn.getResponseMessage());}`
* `else if(httpConn.getResponseCode() == 404){ syso(urlLink + httpConn.getResponseMessage());}`
* `catch(Exception e){}`
* `}}`

### 27) Expert in **Xpath**:
* `https://freecrm.com/`
**1) <span>free</span>**
1. `//span[text()='free']`
1. `//span[contains(text(),'free')]` –recomemded
**<button type="button" data-dismiss="modal" class="close">×</button>**
1. //button[@type='button' and @class='close']
* `https://v4-alpha.getbootstrap.com/components/dropdowns/`
1. `//button            1 of 37`

* `<button class="btn btn-secondary dropdown-toggle" type="button" id="dropdownMenuButton" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false"> Dropdown button </button>`

1. `//button[@class='btn btn-secondary dropdown-toogle']`

* `<div class ="dropdown">`
*    `<button class="btn btn-secondary dropdown-toggle" type="button" id="dropdownMenuButton" data-goggle="dropdown" aria-haspopup="true" aria-expanded="false">`
1. `//div[@class='dropdown']//button[@class='btn btn-secondary dropdown-toggle' and @id='dropdownMenuButton']`
 
**5) xpath with parent::, preceding-sibling::**
`<tr>_</tr>`
`<tr>`
   `<td class="datalistrow">`
      `<input type="checkbox" name="contact_id">`
   `</td>`
   `<td class="datalistrow">`
      `<a href="", _name="test2 test2">test2 test2</a>`
   `</td>`


`//a[test()='test2 test2']//parent::td[@class='datalistrow']//preceding-sibling::td[@class='datalistrow']//input[@name='contact_id']`


### 28) challenges faced using selenium and how to solve them?
* image/text overlapping issues
* deal with Captcha, Barcode form
* doesn't support any non-web based popup, windows,applet applications, Flash, Silverlight.

**difficult to handle:**
* dynamic objects
* works with frames,
* Ajax components,
* timeout resulting from synchronization problem-solve with JS executor.
* Cross-browser testing issues.

### 29)	Where you have applied OOPS Concept in Automation Framework?
we will discuss how and where we applied following OOP's concepts in an Automation Framework.
ABSTRACTION: In Page Object Model design pattern, we write locators (such as id, name, xpath etc.,) in a Page Class. We utilize these locators in tests but we can’t see these locators in the tests. Literally we hide the locators from the tests.

* **INTERFACE:** Basic statement we all know in Selenium is WebDriver driver = new FirefoxDriver();

WebDriver itself is an Interface. So based on the above statement WebDriver driver = new FirefoxDriver(); we are initializing Firefox browser using Selenium WebDriver. It means we are creating a reference variable (driver) of the interface (WebDriver) and creating an Object. Here WebDriver is an Interface as mentioned earlier and FirefoxDriver is a class.

* **INHERITANCE:** We create a Base Class in the Framework to initialize WebDriver interface, WebDriver waits, Property files, Excels, etc., in the Base Class.
We extend the Base Class in other classes such as Tests and Utility Class. Extending one class into other class is known as Inheritance.

* **POLYMORPHISM**
* **METHOD OVERLOADING:** We use implicit wait in Selenium. Implicit wait is an example of overloading. In **Implicit wait** we use different time stamps such as `SECONDS`, `MINUTES`, `HOURS` etc.;

A class having multiple methods with same name but different parameters is called Method Overloading
* **METHOD OVERRIDING:** We use a method which was already implemented in another class by changing its parameters. To understand this you need to understand Overriding in Java.

Declaring a method in child class which is already present in the parent class is called Method Overriding. Examples are get and navigate methods of different drivers in Selenium.

* **ENCAPSULATION:** All the classes in a framework are an example of Encapsulation. In POM classes, we declare the data members using `@FindBy` and initialization of data members will be done using Constructor to utilize those in methods.
Encapsulation is a mechanism of binding code and data together in a single unit.



