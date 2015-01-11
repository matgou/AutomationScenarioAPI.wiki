## Usage :
Adding dependency in pom.xml :

    <dependency>
        <groupId>info.kapable</groupId>
        <artifactId>AutomationScenarioAPI</artifactId>
        <version>0.0.1-SNAPSHOT</version>
    </dependency>

You can use this API in java using the following code :

    ScenarioCaller caller = new ScenarioCaller(scenarioFilePath, "UTF-8");
    int returnCode = caller.launchTest();

## XML Description

The xml-file describe action after action the scenario. Bellow an XML exemple : 

    <Scenario>
	<Action class="info.kapable.sondes.scenarios.action.LancerApplication">
		<param value="http://news.gadz.org/" />
	</Action>
	<Action class="info.kapable.sondes.scenarios.action.AttendreAction">
		<param value="1000" />
	</Action>
	<Action class="info.kapable.sondes.scenarios.action.ClickerAction">
    	<param type="By" selector="xpath" value="//a[contains(text(),'S'identifier')]" />
	</Action>
	<Action class="info.kapable.sondes.scenarios.action.AttendreAction">
		<param value="1000" />
	</Action>
	
	<Action class="info.kapable.sondes.scenarios.action.VerifierTexteDansPageAction">
		<param value="Authentification Universelle" />
		<param value="probleme d'acces au CAS" />
	</Action>
	<Action class="info.kapable.sondes.scenarios.action.SaisirTexteAction">
		<param type="By" selector="id" value="username" />
		<param value="mathieu.goulin.2008" />
	</Action>
	<Action class="info.kapable.sondes.scenarios.action.SaisirTexteAction">
		<param type="By" selector="id" value="password" />
		<param value="oooo" />
	</Action>
	<Action class="info.kapable.sondes.scenarios.action.ClickerAction">
		<param type="By" selector="name" value="submit" />
	</Action>
	
	<Action class="info.kapable.sondes.scenarios.action.AttendreAction">
		<param value="15000" />
	</Action>
	<Action class="info.kapable.sondes.scenarios.action.VerifierTexteDansPageAction">
		<param value="Dernières discussions" />
		<param value="probleme d'accès au site apres authentification" />
	</Action>
	<Action class="info.kapable.sondes.scenarios.action.AttendreAction">
		<param value="10000" />
	</Action>
	<Action class="info.kapable.sondes.scenarios.action.ClickerAction">
		<param type="By" selector="xpath" value="//a[contains(text(),'mon compte')]" />
	</Action>
	<Action class="info.kapable.sondes.scenarios.action.ClickerAction">
		<param type="By" selector="xpath" value="//a[contains(text(),'mon profil')]" />
	</Action>
	<Action class="info.kapable.sondes.scenarios.action.AttendreAction">
		<param value="10000" />
	</Action>
	<Action class="info.kapable.sondes.scenarios.action.VerifierTexteDansPageAction">
		<param value="Mathieu" />
		<param value="probleme dans l'affichage de la page mon profil" />
	</Action>
    </Scenario>