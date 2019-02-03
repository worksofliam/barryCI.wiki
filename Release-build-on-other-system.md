By correctly configuring a barryCI instance and the `barryci.json` file, you can trigger builds to happen on deployment systems. For example, you could setup a `barryci.json` file like so:

```
{
  "build": [{
    "command": "gmake",
    "args": ["BIN_LIB=ILEUSION"]
  }],
  "release": {
    "buildOnly": "true"
  }
}
```

Which means when a release is triggered, it will just build the application as expected. Therefore, you could setup barryCI on a UAT/production environment, setup a new webhook pointing to that instance which only triggers when a Release happens (on GitHub) and then it will build on another machine (e.g. deployment).