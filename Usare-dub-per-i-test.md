Per usare  [travis](https://travis-ci.org/) e' necessario che dub sia in grado di eseguire gli unittest con [unit-thread](https://github.com/atilaneves/unit-threaded).

Per fare cio' e' necessario aggiungere al file `dub.json` una configurazione `unittest`:

```json
 "configurations": [
        {
            "name": "library",
            "targetType": "library"
        },
        {
            "name": "unittest",
            "targetType": "executable",
            "targetName": "test-runner",
            "sourcePaths": ["tests", "src"],
            "mainSourceFile": "tests/app.d",
            "excludedSourceFiles": ["src/app.d"],
            "dependencies": {
               "unit-threaded": "~>0.4.7",
               "dmocks-revived": "~master"
            }
        }
   ]

```
Per eseguirlo:
```
dub test --config=unittest
```

o anche semplicemente:
```
dub test
```

Tratto da [photo-sort](https://github.com/johbo/photo-sort/blob/master/dub.json).