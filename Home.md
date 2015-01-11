Welcome to the AutomationScenarioAPI wiki!

Adding dependency in pom.xml :

    <dependency>
        <groupId>info.kapable</groupId>
        <artifactId>AutomationScenarioAPI</artifactId>
        <version>0.0.1-SNAPSHOT</version>
    </dependency>`

You can use this API in java using the following code :

    ScenarioCaller caller = new ScenarioCaller(scenarioFilePath, "UTF-8");
    int returnCode = caller.launchTest();