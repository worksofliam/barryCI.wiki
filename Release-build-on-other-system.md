By correctly configuring a barryCI instance and the `barryci.json` file, you can trigger builds to happen on deployment systems. For example, you could setup a `barryci.json` file like so:

---

* When a build is triggered: will build into `ILEUDEV` 
* When a release is triggered: will build into `ILEUPROD`

```json
{
  "build": [{
    "command": "gmake",
    "args": ["BIN_LIB=ILEUDEV"]
  }],
  "release": {
    "do_build": false,
    "post_commands": [{
      "command": "gmake",
      "args": ["release", "BIN_LIB=ILEUPROD"]
    }]
  }
}
```

---

* When a release is triggered: will build into `ILEUPROD` - this is useful for deploying on different servers with their own webhook URLs.

```json
{
  "release": {
    "post_commands": [{
      "command": "gmake",
      "args": ["release", "BIN_LIB=ILEUPROD"]
    }]
  }
}
```

---

Which means when a release is triggered, it will just build the application as expected. Therefore, you could setup barryCI on a UAT/production environment, setup a new webhook pointing to that instance which only triggers when a Release happens (on GitHub) and then it will build on another machine (e.g. deployment).