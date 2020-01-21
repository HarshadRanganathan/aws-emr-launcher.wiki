Typical config directory structure will be as follows -

config

&nbsp; &nbsp; &nbsp; &nbsp;│-- configurations.json

&nbsp; &nbsp; &nbsp; &nbsp;│-- default.yaml

&nbsp; &nbsp; &nbsp; &nbsp;│-- <environment_template>.yaml

| File   | Description  |
| ------ | ------ |
|configurations.json    | List of configurations for the EMR cluster (e.g. export properties) |
|default.yaml           | Default yaml configuration file that defines the job flow |
|<environment_template>.yaml | Environment specific configuration. Properties defined here override the default configuration |