![Moon_UP](https://user-images.githubusercontent.com/72404424/188732547-f1d9f84e-f4fa-4d76-809e-7bab7e40d41a.png)

<h1 align="center">Config</h1>

```java
package be.moondevelopment.example;

import be.moondevelopment.moonapi.framework.utils.ConfigUtil;
import be.moondevelopment.moonapi.framework.utils.YamlConfigUtil;
import org.bukkit.plugin.java.JavaPlugin;

public class ExamplePlugin extends JavaPlugin {

    private static ExamplePlugin instance;

    private YamlConfigUtil config;

    @Override
    public void onEnable() {
        instance = this;
        config = ConfigUtil.get(this, "config.yml");

        // String
        System.out.println(config.getString("string"));

        // Int
        System.out.println(config.getInt("int"));

        // Boolean
        System.out.println(config.getBoolean("boolean"));

        // List
        System.out.println(config.getList("list"));

        // Double
        System.out.println(config.getDouble("double"));
    }

    @Override
    public void onDisable() {
    }

    public static ExamplePlugin getInstance() {
        return instance;
    }
    
    public YamlConfigUtil getConfig() {
        return config;
    }
}
```

![Moon_DOWN](https://user-images.githubusercontent.com/72404424/188733603-e19c2bb0-312d-4cb1-b71d-ad1d68c459c6.png)