Welcome to the PineLib wiki! Let's get started, first we obviously need to let our build system know that we're using PineLib; unfortunately we don't have a repository for the artifacts yet so you will need to manually include the JAR file in your project.

1. Download the plugin JAR file (either from [modrinth](https://modrinth.com/plugin/pinelib) or [github releases](https://github.com/NotPiny/PineLib/releases) then make a folder in the root of your project then in your build system and insert the JAR file in the folder (in this case we'll call it `libs` and for our build system we'll be using gradle)

2. Well now we need to actually tell gradle to include the file to do so we will add your typical compileOnly statement (you may be able to shadow the library; however, this hasn't been tested) and specify for it to look for a local file like such:
```gradle
dependencies {
    compileOnly files('libs/PineLib-1.1.0-BETA.jar')
}
```

3. And that's it done, obviously you will need to install the actual plugin server side too (if you haven't done some shadowing of the jar file) but i assume you already know how to do that.