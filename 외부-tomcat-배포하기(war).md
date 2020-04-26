# 외부 tomcat 배포하기 (war)

## 1. tomcat9  설치하기

기본적으로 apt-get 으로 설치하는 방법이 있다. 그러나 그렇게 설치하는 경우 디렉토리가 전부 흩어지는 바람에 찾기 귀찮기 때문에 공식 홈페이지에서 wget으로 다운 받도록 하자.

- wget으로 설치하기

```shell
wget http://apache.tt.co.kr/tomcat/tomcat-9/v9.0.34/bin/apache-tomcat-9.0.34.tar.gz
tar -xvzf http://apache.tt.co.kr/tomcat/tomcat-9/v9.0.34/bin/apache-tomcat-9.0.34.tar.gz
```

- apt 설치하기

```shell
sudo apt update
sudo apt install tomcat9 
```

apt 설치후 디렉토리는 다음과 같다.

> HOME 디렉토리 : /usr/share/tomcat8/
>
> CONF 디렉토리 : /etc/tomcat8/
>
> LOG 디렉토리 : /var/log/tomcat8/
>
> 웹ROOT 디렉토리 : /var/lib/tomcat8/



## 2. tomcat 실행하기

apache-tomcat-9.0.34/bin/ 으로 들어가면 .sh 사용하여 실행, 정지, 버전확인등을 할 수 있다.

- 버전확인

```shell
version.sh
```

- 서버 정지

```shell
shutdown.sh
```

- 서버 실행

```shell
startup.sh
```

tomcat을 돌리고 난 뒤 apache-tomcat-9.0.34/webapps를 확인해야 한다.

```shell
drwxrwxrwx  7 root root     4096 Apr 24 15:57 ./
drwxr-xr-x  9 root root     4096 Apr 24 15:40 ../
drwxr-x---  5 root root     4096 Apr 24 15:57 ROOT/
-rw-r--r--  1 root root 22613352 Apr 24 15:57 ROOT.war
drwxr-x--- 16 root root     4096 Apr 24 15:40 docs/
drwxr-x---  6 root root     4096 Apr 24 15:40 examples/
drwxr-x---  5 root root     4096 Apr 24 15:40 host-manager/
drwxr-x---  5 root root     4096 Apr 24 15:40 manager/
```

sudo를 남발하는 바람에 root 권한이 되었다. sudo는 가능하면 쓰지 말자. 여기서 주목해야할 점은 `ROOT` 와 `ROOT.war`이다. war파일 만들어 이 디렉토리에 넣으면 tomcat이 가동되고 있을 때 알아서 풀어 ROOT디렉토리를 만들어 낸다. 

![](https://t1.daumcdn.net/cfile/tistory/173861264A5701ED6E)

webapps의 폴더는 항상 해당 구조를 표준처럼 유지 해야한다. 여기서 `ROOT`폴더가 `app1`에 해당한다. 현재 설치된 tomcat은 ROOT폴더만 인식하고 있어서 app1을 인식하려면 설정을 수정해야한다. 하나만 서버를 돌린다면 굳이 이름은 바꿀 필요가 없다.



## 3. Java와 gradle로 war 만들기

#### 3.1 build.gradle 설정하기

war 파일생성과 내부의 톰캣을 사용하지 않기 위해선 따로 설정이 필요하다. 

```groovy
plugins {
    id 'org.springframework.boot' version '2.2.6.RELEASE'
    id 'io.spring.dependency-management' version '1.0.9.RELEASE'
    id 'java'
    id 'war' // war 설정
}

group = 'com.codesquad'
version = '0.0.1-SNAPSHOT'
sourceCompatibility = '1.8'

configurations {
    compileOnly {
        extendsFrom annotationProcessor
    }
}

bootWar {
    archiveFileName = "ROOT.war"	// 해당하는 이름으로 war 생성
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jdbc'
    implementation 'org.springframework.boot:spring-boot-starter-web'
    compileOnly 'org.projectlombok:lombok'
    runtimeOnly 'mysql:mysql-connector-java'
    annotationProcessor 'org.projectlombok:lombok'
    providedRuntime 'org.springframework.boot:spring-boot-starter-tomcat'	// 외부톰캣 설정
    testImplementation('org.springframework.boot:spring-boot-starter-test') {
        exclude group: 'org.junit.vintage', module: 'junit-vintage-engine'
    }
}

test {
    useJUnitPlatform()
}

```



#### 3.2 Java tomcat 초기화 설정

```java
public class WebInitializer extends SpringBootServletInitializer {
    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder builder) {
        return builder.sources(SideDish06Application.class);
    }
}
```

config 클래스를 만들거나, main에서 해당 로직을 넣어도 상관없다.



## 4. 배포하기

파일을 빌드하면 jar처럼 build/libs/ 에 war가 있을 것이다. 그것을 그대로 webapps에 저장하면 된다.

```shell
cp ROOT.war /apache-tomcat-9.0.34/webapps
```

조금만 기다리면 tomcat이 `ROOT.war` 에서 `ROOT/` 만들어 준다. 

생성이 안될경우 tomcat을 껐다가 켜보자.

그럼 배포 끝! 



### 출처

- https://jang8584.tistory.com/72
- 자바지기 동영상 https://www.youtube.com/watch?v=_GkOmt_3hjM&t=649s
- Spring 공식문서 
  - https://spring.io/blog/2014/03/07/deploying-spring-boot-applications
  - https://docs.spring.io/spring-boot/docs/current/reference/html/howto.html#howto-traditional-deployment