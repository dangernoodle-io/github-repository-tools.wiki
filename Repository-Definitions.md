A repository definition is a `json` file, whose name is that of the repository, consists of two fields: a `name` and `organization`.

```json
{
    "name": "github-repository-tools",
    "organization": "dangernoodle-io"
}
```

which in turn can be used to create an uninitialized repository in `Github`, the same as if you created a new repository
via the website and did not change any of the defaults presented. As a use case, this is pretty boring...

The following represents a repository initialized with a `README` that has granted a team write access to the repository 
and enabled some branch protections on `master`.

```json
{
    "name": "grt-test-repository",
    "organization": "dangernoodle-io",
    "settings": {
        "initialize": true,
        "teams": {
            "bots": "write"
        },
        "branches": {
            "protections": {
                "master": {
                    "requireReviews": {
                        "dismissStaleApprovals": true,
                        "requireCodeOwner": true
                    },
                    "requiredStatusChecks": {
                        "requireUpToDate": true,
                        "contexts": [
                            "grt-test-repository"
                        ]
                    },
                    "pushAccess": {
                        "teams": [
                            "bots"
                        ]
                    }
                }
            }
        }
    }
 }
 ```
A complete list of possible options can be found in the 
[schema definition](https://github.com/dangernoodle-io/github-repository-tools/blob/master/src/main/resources/repository-schema.json).
 
While the `name` and `organization` fields are marked as `optional` in the schema, they are
indeed required and an error will be thrown if they are not found.
 