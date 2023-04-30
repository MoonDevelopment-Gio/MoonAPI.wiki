![Moon_UP](https://user-images.githubusercontent.com/72404424/188732547-f1d9f84e-f4fa-4d76-809e-7bab7e40d41a.png)

<h1 align="center">Database</h1>

```java
package be.moondevelopment.example;

import be.moondevelopment.moonapi.framework.database.MySQL;
import be.moondevelopment.moonapi.framework.utils.ConfigUtil;
import be.moondevelopment.moonapi.framework.utils.YamlConfigUtil;
import org.bukkit.plugin.java.JavaPlugin;

import java.sql.ResultSet;
import java.sql.SQLException;

public class ExamplePlugin extends JavaPlugin {

    private static ExamplePlugin instance;

    private MySQL mySQL;

    private YamlConfigUtil config;

    @Override
    public void onEnable() {
        instance = this;
        config = ConfigUtil.get(this, "config.yml");
        
        // Connect
        mySQL = new MySQL(
                config.getString("mysql.host"), 
                config.getInt("mysql.port"), 
                config.getString("mysql.database"), 
                config.getString("mysql.username"), 
                config.getString("mysql.password")
        );
        mySQL.connect();

        // Create table
        try {
            mySQL.executeUpdate("CREATE TABLE IF NOT EXISTS example(id INT, name VARCHAR);");
        } catch (SQLException x) {
            x.printStackTrace();
        }

        // Insert data
        try {
            mySQL.executeUpdate("INSERT INTO example(id, name) VALUES(?,?);",
                    1,
                    "MoonDevelopment"
            );
        } catch (SQLException x) {
            x.printStackTrace();
        }

        // Get data
        try {
            ResultSet rs = mySQL.executeQuery("SELECT * FROM example WHERE id = ?;",
                    1
            );
            while (rs.next()) {
                System.out.println(rs.getString("name"));
            }
        } catch (SQLException x) {
            x.printStackTrace();
        }

        // Update data
        try {
            mySQL.executeUpdate("UPDATE example SET name = ? WHERE id = ?;",
                    "MoonDevelopment-Updated",
                    1
            );
        } catch (SQLException x) {
            x.printStackTrace();
        }

        // Delete data
        try {
            mySQL.executeUpdate("DELETE FROM example WHERE id = ?;",
                    1
            );
        } catch (SQLException x) {
            x.printStackTrace();
        }
    }

    @Override
    public void onDisable() {
        // Disconnect
        mySQL.disconnect();
    }

    public static ExamplePlugin getInstance() {
        return instance;
    }

    public MySQL getMySQL() {
        return mySQL;
    }
}


```

![Moon_DOWN](https://user-images.githubusercontent.com/72404424/188733603-e19c2bb0-312d-4cb1-b71d-ad1d68c459c6.png)