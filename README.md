I added the `kysely` and `expo-sqlite` packages to the project, then wrote a basic query.

Works:

```
expo start
```

```
expo run:android
```

Does not work:

```
expo run:android --variant=release
```

```
expo export --platform android --output-dir dist --clear
```
