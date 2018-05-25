A repository definition is a `json` file (whose name is that of the repository) that consists of two fields,
a `name` and `organization`

```json
{
    "name": "github-repository-tools",
    "organization": "dangernoodle-io"
}
```

which in turn can be used to create an uninitialized repository in `Github`. The same as if you created a new
repository via the website and did not change any of the defaults presented. 

As a use case, this is pretty boring.

The following represents a repository initialized with a `README` that has granted a team `write` access and enabled 
some branch protections on `master`.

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
 
While the `name` and `organization` fields are marked as `optional`, they are indeed required and an error will be thrown 
if they are not found.
 
## Repository Defaults

If you are an organization that needs to create a lot of repositories, odds are you will have a set convention every
repository should follow. Enter the default definition file, `github-repository-tools.json`, which must be placed 
at the top level of your [definitions repository](https://github.com/dangernoodle-io/github-repository-tools/wiki/Definition-Repository). 

Values that are not explicitly defined are assumed to be not enabled.

You can define default settings that will be applied to every repository created by the utility. If all of your created 
repositories followed the definition above, it could be moved to the `defaults` file minus the  `name` field, leaving you 
with this simple definition file:

```json
{
    "name": "grt-test-repository"
}
```

**CAVEAT**: At this time, you must have a `github-repository-tools.json` in your `definitions` repository, although it 
may be just an empty `json` block:

```json
{
}
```

## Definition Merging

It is possible to augment and/or override values set in the `defaults` file by specifying them in the actual repository
definition file.

### Augmenting

Continuing with the example from above, if you wanted to create a label with a specific repository, your definition
file would look like this:

```json
{
    "name": "grt-test-repository",
    "settings" : {
        "labels": {
            "wip": "#89e5da"
        }
    }
}
```

or if you wanted to add an outside collaborator:

```json
{
    "name": "grt-test-repository",
    "settings" : {
        "collaborators": {
            "jdoe": "write"
        }
    }
}
```

### Overriding

Let's say you wanted to add an additional team to a specific repository, the definition file would look like this:

```json
{
    "name": "grt-test-repository",
    "settings" : {
        "teams": {
            "bots": "write",
            "devs": "write"
        }
    }
}
```

If you override a setting found in the `defaults` file **AND** you wish to retain the `defaults`, you must explicity
list them in the repository definition. This is especially important to note for `branch protections` which supports
a lot of configuration settings.

For example, if you wanted to only `requireReviews` for a repository but disable the additional options set in
the `defaults, your repository definition file would look like this:

```json
{
    "name": "grt-test-repository",
    "settings": {
        "branches": {
            "protections": {
                "master": {
                    "requireReviews": {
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

If you wish to disable all protections for a branch, your repository definition file would look like this:

 ```json
{
    "name": "grt-test-repository",
    "settings": {
        "branches": {
            "protections": {
                "master": null
            }
        }
    }
}
```
If your `defaults` file declares no branch protections, this is not required.

