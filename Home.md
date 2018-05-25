### Examples

Examples of repository definitions can be found [here](https://github.com/dangernoodle-io/dangernoodle-io-repos).

## Usage

### Docker

It is recommended that you create an alias or shell function to abstract away the `docker` command

```bash
export DEFINITION_REPOSITORY=<PATH TO DEFINITION_REPOSITORY>

function github-repository-tools {
    docker pull dangernoodle/github-repository-tools
    docker run -it --rm \
      -v ${DEFINITION_REPOSITORY}:/definition-repository \
      dangernoodle/github-repository-tools \
      --repoDir /definition-repository $@
}
```

leaving you with just the following to invoke the tool

```bash
github-repository-tools repository <NAME OF REPOSITORY>
```

### Uber Jar

If you are unable or do not wish to use `docker`, an uber jar is [available](https://search.maven.org/#search%7Cga%7C1%7Ca%3A%22github-repository-tools%22)
that may be used from the command line. 

Download and execute using the following:

```
java -Dlogback.configurationFile=<PATH-TO-FILE> -jar github-repository-tools-<VERSION>-shaded.jar
```

You may use the same [logback.xml](https://github.com/dangernoodle-io/github-repository-tools/blob/master/src/main/resources/logback.xml)
configuration used inside the docker container or you may supply your own. `Java 8` is required to execute the jar.
