### Migration to version 2

Almost all custom configuration from version 1 was rewritten as gradle plugins:
* [ru.vyarus.pom](https://github.com/xvik/gradle-pom-plugin) 
* [ru.vyarus.java-lib](https://github.com/xvik/gradle-java-lib-plugin) 
* [ru.vyarus.github-info](https://github.com/xvik/gradle-github-info-plugin) 
* [ru.vyarus.quality](https://github.com/xvik/gradle-quality-plugin) 
* [ru.vyarus.animalsniffer](https://github.com/xvik/gradle-animalsniffer-plugin)

Now all build specific configuration is in one small file: `build.gradle`

Update generator:
```bash
$ npm install -g generator-lib-java
```

Run generator:
```bash
$ yo lib-java
```

If you preserved `yo-rc.json` file from the previous generation then you will not have to answer questions again.

After generation, modify `build.gradle`:
* if you use other plugins in project add them into `plugins` section
* copy dependencies from `build-deps.gradle`

Now you can remove:
* `build-deps.gradle`
* all gradle scripts in `gradle/` folder

You can also remove quality tools configs located in `gradle/config`. All default configs are used implicitly now by ru.vyarus.quality plugin. 

NOTE: these configs was reworked for easier maintenance and readability (all not used checks are commented).
So if you used customized configs you can either continue using them (check config names! [some files have to be renamed](https://github.com/xvik/gradle-quality-plugin#configuration-files)) or [setup new default configs](https://github.com/xvik/gradle-quality-plugin#configuration-files) and modify them.

After version 2 generator update function doesn't make much sense: you should manually update plugins using `dependencyUpdates` task and `wrapper` task to update bundled wrapper version (called after wrapper version change in build file). 