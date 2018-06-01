Welcome to the GradleReference wiki!

### Dependency Tree
Use below plugin to create dependency matrix. Execute via Gradle reporting - projectReport

    apply plugin: "project-report"


### Exclude Transitive Dependencies
	compile('com.oracle.jdbc:ojdbc8:12.2.0.1') {
                transitive = false //Excludes all
		exclude group: 'com.oracle.jdbc', module: 'oraclepki' //Exclude specific dependency 
		exclude group: 'com.oracle.jdbc', module: 'osdt_cert'
		exclude group: 'com.oracle.jdbc', module: 'osdt_core'
	}

If required at Global project level, use

     configurations.all {
          transitive = false
     }
