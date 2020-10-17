<JPA에서 쓰는 형태로 데이터베이스 경로세팅>
처음 heroku 받으면 계정 > 프로젝트 > Settings > Config var에 연동된 DB정보가 “DATABASE_URL”에 들어있음


여기서 postgres://[ID]:[PW]@[URL]/[DB명]
JDBC_DATABASE_URL_ONLY 에는 postgres://[URL]/[DB명]
JDBC_DATABASE_USERNAME 에는 [ID]
JDBC_DATABASE_PASSWORD 에는 [PW]
로 나누어 새로 만듬


application.properties 파일에서 Heroku의 config var를 읽어오도록 수정함

`#spring.datasource.url=jdbc:postgresql://localhost:5432/springdata`
`spring.datasource.url: ${JDBC_DATABASE_URL_ONLY:jdbc:postgresql://localhost:5432/springdata}`
`spring.datasource.username: ${JDBC_DATABASE_USERNAME:postgres}`
`spring.datasource.password: ${JDBC_DATABASE_PASSWORD:1234}`






<JPA DDL-auto 설정>
application.properties 파일에 설정함

`#ddl-auto를 설정하면 자동으로 DB에 테이블 생성함`
`# ㄴ create:매번drop+새로만듬. (위험하나 개발시 편함!) [개발계]`
`# ㄴ update:alter명령수행. 데이터유지되나,처리시간이 길어져서 일시장애 발생가능(주의해야함) [검증계]`
`# ㄴ validate:DB변경안하고 테이블 변경있으면 에러만발생시킴  [운영계]`
`spring.jpa.hibernate.ddl-auto= ${JPA_DDL_AUTO:create}`

Config Vars에는 update로 세팅해놓아서 데이터손실을 막도록 한다.


향후 운영계에는 JPA_DDL_AUTO를 validate로 설정하여 변경여부 확인만 한다.
변경이 감지되면 스프링부트 시작은 되지만, / 경로 호출시에 서버에러 표시되며, 로그에는 validate 관련 오류들이 뜸..
`2020-10-17T13:17:58.251180+00:00 app[web.1]: Caused by: org.hibernate.tool.schema.spi.SchemaManagementException: Schema-validation: missing column [errtest] in table [team]`
`2020-10-17T13:17:58.251180+00:00 app[web.1]: at org.hibernate.tool.schema.internal.AbstractSchemaValidator.validateTable(AbstractSchemaValidator.java:136) ~[hibernate-core-5.4.21.Final.jar!/:5.4.21.Final]`
`2020-10-17T13:17:58.251181+00:00 app[web.1]: at org.hibernate.tool.schema.internal.GroupedSchemaValidatorImpl.validateTables(GroupedSchemaValidatorImpl.java:42) ~[hibernate-core-5.4.21.Final.jar!/:5.4.21.Final]`
`2020-10-17T13:17:58.251181+00:00 app[web.1]: at org.hibernate.tool.schema.internal.AbstractSchemaValidator.performValidation(AbstractSchemaValidator.java:89) ~[hibernate-core-5.4.21.Final.jar!/:5.4.21.Final]`
`2020-10-17T13:17:58.251181+00:00 app[web.1]: at org.hibernate.tool.schema.internal.AbstractSchemaValidator.doValidation(AbstractSchemaValidator.java:68) ~[hibernate-core-5.4.21.Final.jar!/:5.4.21.Final]`
`2020-10-17T13:17:58.251182+00:00 app[web.1]: at org.hibernate.tool.schema.spi.SchemaManagementToolCoordinator.performDatabaseAction(SchemaManagementToolCoordinator.java:192) ~[hibernate-core-5.4.21.Final.jar!/:5.4.21.Final]`
`2020-10-17T13:17:58.251182+00:00 app[web.1]: at org.hibernate.tool.schema.spi.SchemaManagementToolCoordinator.process(SchemaManagementToolCoordinator.java:73) ~[hibernate-core-5.4.21.Final.jar!/:5.4.21.Final]`
`2020-10-17T13:17:58.251183+00:00 app[web.1]: at org.hibernate.internal.SessionFactoryImpl.<init>(SessionFactoryImpl.java:316) ~[hibernate-core-5.4.21.Final.jar!/:5.4.21.Final]`
`2020-10-17T13:17:58.251183+00:00 app[web.1]: at org.hibernate.boot.internal.SessionFactoryBuilderImpl.build(SessionFactoryBuilderImpl.java:469) ~[hibernate-core-5.4.21.Final.jar!/:5.4.21.Final]`
`2020-10-17T13:17:58.251184+00:00 app[web.1]: at org.hibernate.jpa.boot.internal.EntityManagerFactoryBuilderImpl.build(EntityManagerFactoryBuilderImpl.java:1259) ~[hibernate-core-5.4.21.Final.jar!/:5.4.21.Final]`
`2020-10-17T13:17:58.251184+00:00 app[web.1]: at org.springframework.orm.jpa.vendor.SpringHibernateJpaPersistenceProvider.createContainerEntityManagerFactory(SpringHibernateJpaPersistenceProvider.java:58) ~[spring-orm-5.2.9.RELEASE.jar!/:5.2.9.RELEASE]`
`2020-10-17T13:17:58.251185+00:00 app[web.1]: at org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean.createNativeEntityManagerFactory(LocalContainerEntityManagerFactoryBean.java:365) ~[spring-orm-5.2.9.RELEASE.jar!/:5.2.9.RELEASE]`
`2020-10-17T13:17:58.251185+00:00 app[web.1]: at org.springframework.orm.jpa.AbstractEntityManagerFactoryBean.buildNativeEntityManagerFactory(AbstractEntityManagerFactoryBean.java:391) ~[spring-orm-5.2.9.RELEASE.jar!/:5.2.9.RELEASE]`
`2020-10-17T13:17:58.251186+00:00 app[web.1]: ... 4 common frames omitted`
`2020-10-17T13:17:58.251186+00:00 app[web.1]:`




heroku에 배포하기(+실행)
D:\heroku_test\java-getting-started> git push heroku main


herkoku 실시간 로그 보기
D:\heroku_test\java-getting-started> heroku logs --tail

