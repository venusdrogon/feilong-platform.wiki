pom.XML


## 1.


```XML
<properties>
...
<replacer.health-for-monitorPath>${basedir}/target/${project.build.finalName}/health-for-monitor.txt</replacer.health-for-monitorPath>
...
</properties>

```

## 2.

```XML
		<plugin>
			<groupId>com.google.code.maven-replacer-plugin</groupId>
			<artifactId>replacer</artifactId>
			<version>${v.replacer}</version>
			<executions>
			...

				<execution>
					<id>health-for-monitor.txt</id>
					<phase>package</phase>
					<goals>
						<goal>replace</goal>
					</goals>
					<configuration>
						<ignoreErrors>${replacer.ignoreErrors}</ignoreErrors>
						<file>${replacer.health-for-monitorPath}</file>
						<token>health_for_monitor_Maven_Install_Will_Replace</token>
						<value>${commit_version}</value>
						<regexFlags>
							<regexFlag>CASE_INSENSITIVE</regexFlag>
							<regexFlag>MULTILINE</regexFlag>
						</regexFlags>
					</configuration>
				</execution>

      ...
			</executions>
		</plugin>
```


## 3

新增

```
reebok-store-frontend/src/main/webapp/health-for-monitor.txt
```

文件

里面内容

```
health_for_monitor_Maven_Install_Will_Replace
```
