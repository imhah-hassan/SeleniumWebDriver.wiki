System.setProperty("webdriver.chrome.driver",  "C:\\Formation\\Selenium\\WebDriver\\chromedriver.exe");


// Pour supprimer le message : "Chrome est contrôlé par un logiciel de test automatisé
ChromeOptions options = new ChromeOptions();
options.addArguments("disable-infobars");
options.addArguments("--start-minimized");
driver = new ChromeDriver(options);
