Each application has a varying set of arguments. To accommodate this, the applications can define the yaml config with placeholders and supply the values as input variables when invoking the EMR Launcher script.

Consider below example where we have defined a config with placeholders:

```yaml
Emr:
  Name: &EmrName '${ENVIRONMENT}-data-loading-cluster'
  Steps:
    - Name: Spark Application
      ActionOnFailure: *ContinueCluster
      Args: [spark-submit,
            --deploy-mode, cluster,
            --class, com.example,
            --driver-java-options,
            '-Dconfig.resource=/config/${ENVIRONMENT}.conf',
            's3://elasticmapreduce/amiroller/AWSJavaClientRuntime-${VERSION}.jar']
```

where the placeholders defined are ENVIRONMENT & VERSION.

When invoking the script, you will have to pass the placeholder values as a dict:

```python
{
    'ENVIRONMENT': 'prod',
    'VERSION': '1.0'
}
```

The script will substitute the placeholders with the input values and launch the EMR cluster.