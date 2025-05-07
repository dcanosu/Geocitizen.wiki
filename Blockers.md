# Blockers During the Backend Building Process of the App:

The main blockers we encountered during the process of building this app were related to the dependencies already included in the `pom.xml` file. Some of the dependencies were deprecated, which caused issues with the backend build. To fix this, we had to update or change several dependencies in the `pom.xml` file.

### 1. Changing the Facebook Version
We had to change the Facebook version to a supported one:

```bash
echo "➡️  Changing Facebook version"
# Change line 37 to update the Facebook version
sed -i 's|<springframework.social.facebook.version>3\.0\.0\.M3</springframework.social.facebook.version>|<springframework.social.facebook.version>2.0.3.RELEASE</springframework.social.facebook.version>|' pom.xml
```

### 2. Changing servlet-api to javax.servlet-api
We needed to replace the deprecated servlet-api with the more recent javax.servlet-api:

```bash
echo "➡️  Changing servlet-api to javax.servlet-api"
# Change line 199 to update the artifactId
sed -i 's|<artifactId>servlet-api</artifactId>|<artifactId>javax.servlet-api</artifactId>|' pom.xml
```

### 3. Adding Maven WAR Plugin Version
We added the version of the Maven WAR plugin to avoid compatibility issues:

```bash
echo "➡️  Adding Maven WAR version"
# Add a new line after line 500 with the version
sed -i '500s|<artifactId>maven-war-plugin</artifactId>|<artifactId>maven-war-plugin</artifactId>\n                <version>3.3.2</version>|' pom.xml
```

### 4. Adding a New Repository
We had to add a new repository in the pom.xml to resolve some dependency issues:

```bash
echo "➡️  Adding a new repository"
# Add a new repository after line 584
sed -i '584a\
        <repository>\
            <id>central</id>\
            <url>https://repo.maven.apache.org/maven2</url>\
            <snapshots>\
                <enabled>false</enabled>\
            </snapshots>\
        </repository>\' pom.xml
```

By making these changes, we were able to resolve the issues and successfully build the app.

# Blockers During the Frontend Process of the App

The main blockers we encountered during the process of building this app were related to the dependencies already included in the `` file. Some of the dependencies were deprecated, which caused issues with the frontend build. To fix this, we had to update or change several dependencies in the `` file.

