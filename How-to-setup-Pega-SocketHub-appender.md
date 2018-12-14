There are two options.
# Persistent: prlogging.xml
```
	<appender name="ASYNC" class="com.pega.apache.log4j.AsyncAppender">
		<param name="BufferSize" value="512"/>
		<param name="Blocking" value="false"/>
		<filter class="com.pega.apache.log4j.varia.LevelMatchFilter">
			<param name="LevelToMatch" value="ALERT"/>
			<param name="AcceptOnMatch" value="false"/>
		</filter>
		<appender-ref ref="CONSOLE"/>
		<appender-ref ref="PEGA"/>
		<!-- Добавляем этот аппендер в дестинейшны логов -->
		<appender-ref ref="SOCKETHUB"/>		
	</appender>

	<!-- Настраиваем этот аппендер -->	
	<appender name="SOCKETHUB" class="com.pega.apache.log4j.net.SocketHubAppender">
		<param name="Port" value="30332"/>
	</appender>
```

# Until next system reboot: Runtime Activity java step:
```
com.pega.apache.log4j.net.SocketHubAppender appender = new com.pega.apache.log4j.net.SocketHubAppender();
appender.setPort(30332);
appender.setName("SOCKETHUB");
appender.activateOptions();
com.pega.apache.log4j.AsyncAppender asyncAppender = (com.pega.apache.log4j.AsyncAppender) com.pega.apache.log4j.Logger.getRootLogger().getAppender("ASYNC");
asyncAppender.addAppender(appender);
```