Declare dataprovider
=========================

public class Exercice5 {
....

***

@DataProvider(name="comptes")
  public Object [][] logins() 
  {	return new Object[][] 
		{
			{"admin", "test"}
		};
  }

  @BeforeClass(alwaysRun = true)
  public void setUp() throws Exception {




Use data in test
==================

  @Test(dataProvider="comptes")
  public void testLogin(String login, String pwd) {

