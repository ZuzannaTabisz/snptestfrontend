# snp-app

## Starting the application

```
docker-compose up --build
```

## Starting the application with log saving

```
docker-compose up --build 2>&1 | tee build_log.txt
```

## Database

```
http://localhost:8081
```

## Backend

```
http://localhost:8080
```

### Database connection test

```
[http://127.0.0.1:8080/test-db](http://127.0.0.1:8080/test-db)
```

### Test adding a row (POST should be used instead of GET, but there is no frontend yet)

```
[http://127.0.0.1:8080/add-analysis-result?normalSequence=AGTC&wildSequence=TGCA&result=positive%22](http://127.0.0.1:8080/add-analysis-result?normalSequence=AGTC&wildSequence=TGCA&result=positive%22)
```

### Test displaying items from the database

```
[http://127.0.0.1:8080/analysis-results](http://127.0.0.1:8080/analysis-results)
```

## Frontend

```
http://localhost:3000
```
