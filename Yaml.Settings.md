## Settings file
```yaml
default: &default
  database_name: dev_database
  pool: 5
  credentials:
    username: username
    password: password123
  
development:
  <<: *default
  
staging:
  <<: *default
  database_name: staging_database
  
production:
  <<: *default
  database_name: prod_database
  username: secret_username
  password: secret_password123
```

## Using
```cs
var settings = new YamlSettingsBuilder()
  .SetConfig(this.GetType().Assembly, "Config", "database")
  .Build();

settings.ChangeEnvironment("development");
// devDatabase = dev_database
var devDatabase = settings.Current.database_name;

settings.ChangeEnvironment("staging");
// stagingDatabase = staging_database
var stagingDatabase = settings.Current.database_name;
            
settings.ChangeEnvironment("production");
// productionUsername = secret_username
// productionDatabase = staging_database
var productionUsername = settings.Current.credentials.username;
var productionDatabase = settings.Current.database_name;

```