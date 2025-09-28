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

## Openshift
### Deployment
- Apply deployment with:
```
oc apply -f <deployment.yaml>
```
- Insert the secret MongoDB uri via:
```
oc create secret generic db-uri-secret \
  --from-literal=DB_URL='<PUT_SECRET_URI_HERE>ssl=true'
```
### Looking inside a deployment in Openshift
- First, check the deployments via:
```
oc get pods
```
- You can connect your port to a port used by the openshift development via:
```
oc port-forward deployment/walkamile-dep 8000:8000
```
And then navigate to localhost:8000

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