# Using Maven repository to download Java Checker

Currently unavailable (the Maven repository has outdated files).

# Manually downloading the Java Checker shading file

Download [Java Checker (Shading)](http://minecraft.curseforge.com/projects/java-version-checker/files/2274255) and place it in the **libs** folder.

```
configurations{
    shade
    compile.extendsFrom shade
}

<your buildscript info is somewhere here>

dependencies{
    shade files('libs/JavaCheckerShade  MC-UNIVERSAL  v1.3.jar')
}

<your mod info is somewhere here>

minecraft{
    srgExtra "PK: chylex/javacheck <yourmodname>/shade/javacheck"
}

reobf{
    jar{
        extraLines "PK: chylex/javacheck bsm/javacheck"
    }
}

jar{
    configurations.shade.each{ dep ->
        from(project.zipTree(dep)){
            exclude 'META-INF', 'META-INF/**', 'mcmod.info'
        }
    }
  
    manifest{
        attributes 'TweakClass': '<yourmodname>.shade.javacheck.Java<version>Checker'
    }
}
```