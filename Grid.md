# Start hub (Grid)
java -jar selenium-server-standalone-3.6.0.jar -role hub

check console
http://localhost:4444/grid/console

# Start first remote and register on grid
java -Dwebdriver.chrome.driver=D:/Formation/Selenium/chromedriver.exe -jar selenium-server-standalone-3.6.0.jar -role webdriver -hub http://localhost:4444/grid/register -port 5566

# Start second remote and register on grid
java -Dwebdriver.gecko.driver=D:/Formation/Selenium/geckodriver.exe -jar selenium-server-standalone-3.6.0.jar -role webdriver -hub http://localhost:4444/grid/register -port 5577