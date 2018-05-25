A definition repository is nothing more then a simple directory structure containing your repository
definitions.

The basic structure is as follows:

```
├── credentials.json
├── github-repository-tools.json
└── repositories
    ├── dangernoodle-io-build-pom.json
    ├── dangernoodle-io-org-pom.json
    ├── dangernoodle-io-repos.json
    ├── github-repository-tools.json
    └── hello-dangernoodle.json
```

#### credentials.json

This file should contain the `oauth` token you created in `Github`

```json
{
    "github" : "github-oath-token-1234"
}
```

along with any other credentials that may be needed if you are adding your own custom commands or additional
workflow steps.

```json
{
    "github" : "github-oath-token-1234",
    "jenkins" : {
        "username" : "jdoe",
        "password" : "*****"
    },
    "other" : "other-token-1234"
}
```


#### github-repository-tools.json

The `defaults` file, see the [Repository Definitions](https://github.com/dangernoodle-io/github-repository-tools/wiki/Repository-Definitions)
wiki page for more details.

#### repositories

All definition files should live in this directory. You are free to create additional subdirectories if you wish to avoid 
a completely flat structure.
