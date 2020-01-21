We use [YAML](http://yaml.org/spec/1.2/spec.html) to define the emr flow definitions. YAML is designed to be readable by humans and is a superset of JSON.

You can refer this [guide](https://learnxinyminutes.com/docs/yaml/) to learn YAML.


For EMR cluster configuration via YAML, we currently support only below job flow definitions:

    1. EMR Name
    2. Log Uri
    3. Release Label
    4. Instances
    5. Applications
    6. BootstrapActions
    7. Configurations
    8. JobFlowRole
    9. ServiceRole
    10.Tags
