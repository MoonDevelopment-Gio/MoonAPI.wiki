![Moon_UP](https://user-images.githubusercontent.com/72404424/188732547-f1d9f84e-f4fa-4d76-809e-7bab7e40d41a.png)

<h1 align="center">Modules</h1>

**Main File**

```java
package be.moondevelopment.example;

import be.moondevelopment.moonapi.framework.modules.ModuleManager;
import org.bukkit.plugin.java.JavaPlugin;

public class ExamplePlugin extends JavaPlugin {

    private static ExamplePlugin instance;

    private ModuleManager moduleManager;

    @Override
    public void onEnable() {
        instance = this;

        // Load the Modules located in the "module" folder
        moduleManager.load("be.moondevelopment.example.module");
    }

    @Override
    public void onDisable() {
        // Unload the Modules located in the "module" folder
        moduleManager.unload();
    }

    public static ExamplePlugin getInstance() {
        return instance;
    }
}
    public YamlConfigUtil getConfig() {
        return config;
    }
}

```

<br />

**Test Module "Located in module.test"**

```java
package be.moondevelopment.example.module.test;

import be.moondevelopment.moonapi.framework.modules.AbstractModule;

public class TestModule extends AbstractModule {
    public TestModule() {
        // Activate the module
        super(true);
    }

    @Override
    public void onEnable() {
        // Do stuff when the module is enabled
    }

    @Override
    public void onDisable() {
        // Do stuff when the module is disabled
    }
}


```

![Moon_DOWN](https://user-images.githubusercontent.com/72404424/188733603-e19c2bb0-312d-4cb1-b71d-ad1d68c459c6.png)