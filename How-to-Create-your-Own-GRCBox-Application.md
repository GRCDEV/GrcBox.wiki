This pages illustrates how to create a simple GrcBox application.
We recommend you to read: http://www.grc.upv.es/software/grcbox/Mobiquitous.pdf

# Creating a Java Application
The GrcBoxClient project in our github repository contains some example clients that illustrate the use of the GrcBox resources to create your own GrcBox Java application.

### Creating your own Java Application
the most important steps when creating your own application are:

   - Register your application into the server
   - Start a new thread to send periodical keep alive to the server
   - Register your own rules
   - Use your rules
   - Remove your application/rules from the server

### Resgistering your application
The first thing an application must do before being able to register any rule y to register itself in the GrcBoxServer. To do so it must use the /apps resource. After registering the server returns a "secret" that must be used to authenticate future interactions between the application and the server.

```
synchronized private void doRegister(){
	Log.v(TAG, "doRegister");
	if(appName == null || !mustRegister || registered){
		return;
	}
	/*
	 * Register a new application
	 */
	AppsResource appsResource = clientResource.getChild("/apps", AppsResource.class);

	IdSecret myIdSecret = null;
	try{
		myIdSecret = appsResource.newApp(appName);
	}
	catch(ResourceException e){
		if(e.getCause() instanceof UnknownHostException){
			return;
		}
		e.printStackTrace();
	}
	/*
	 * Get the information stored in the server. 
	 */
	app = new GrcBoxAppInfo(myIdSecret.getAppId(), appName, System.currentTimeMillis());

	keepAliveTime = myIdSecret.getUpdatePeriod();
	/*
	 * Add authentication information to clientResource class
	 */
	ChallengeResponse authentication = new ChallengeResponse(
			ChallengeScheme.HTTP_BASIC, 
			Integer.toString(myIdSecret.getAppId()), 
			Integer.toString(myIdSecret.getSecret()).toCharArray());

	clientResource.setChallengeResponse(authentication);
	appResource = clientResource.getChild("/apps/"+app.getAppId(), AppResource.class);
	Log.v(TAG, "Register:Starting Keep Alive: time " +keepAliveTime);
	keepAliveMonitor = scheduler.scheduleAtFixedRate(
			sendKeepAlive, keepAliveTime/3, 
			keepAliveTime/3,
			TimeUnit.MILLISECONDS);
	for(GrcBoxRule rule: rulesCached){
		registerNewRule(rule);
	}
	setRegistered(true);
}
```

### Keep Alive thread
After registering, a keep alive message must be periodically sent to the server.

```
private final Runnable sendKeepAlive = new Runnable() {
		@Override
		public void run() {
			try{
				appResource.keepAlive();
				setRegistered(true);
			}
			catch(ResourceException e){
				parseResourceException(e);
			}
			Log.v("KEEPALIVE", "Keep alive App "+app.getAppId());
		}
	};
```

### Registering your rule
Register a new rule is as simple as calling the method newRule from the resource RulesList.
```
try{
	RulesResource rulesRes = clientResource.getChild("/apps/"+app.getAppId()+"/rules", RulesResource.class);
	List<GrcBoxRule> list = rulesRes.newRule(rule).getList();
	rule = list.get(list.size()-1);
	return rule;
}
catch(ResourceException e ){
	parseResourceException(e);
}
```

### Remove your application
When your application is closed it must removed itself from the GrcBox database.
```
try{
	cancelKeepAlive();
	appResource.rm();
	clientResource.release();
	setRegistered(false);
}
catch(ResourceException e){
	parseResourceException(e);
}
```

# Creating an Android Application
The GRCBox is clearly focused on its use with smartphones. To allow developers to easily implement GRCBox enabled applications we have created an Android Library. 
## The Android Library
The project GrcBoxLib contains an Android library that provide GrcBox functionalities, the project AndroidRules uses this library to allow defining rules manually from the mobile phone.

Look at the [JavaDoc](http://grcdev.github.io/GrcBox/GrcBoxLib/doc/) to check the methods available.