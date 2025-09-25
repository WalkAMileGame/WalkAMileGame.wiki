## Project installation
- Clone the repository with the command:  
```
git clone git@github.com:WalkAMileGame/WalkAMileGame.git

```
- Install with the command:  
```
poetry install --no-root  
```
- Add file `.env`, and place Mongo_uri inside it.

### Environment
- Enter the environment via:  
```
eval &(poetry env activate)
```

### Server
- You may run the backend server with:  

```
uvicorn backend.main:app
```
- You may run the frontend server with:  

TODO

### Docker
- You may run the backend container via:  

```
docker run -p 8000:8000 walkamile
```
- You may run the backend container via:  

TODO

### Tests
- You may run the tests via:
```
invoke test
```

### Lint
- Lint can be run via:
```
invoke lint
```