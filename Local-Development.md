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
eval "$(poetry env activate)"
```

### Server
- You may run the backend server with:  

```
invoke server --backend
```
- You may run the frontend server with:  
```
invoke server --frontend
```
### Docker
- You may run the backend container via:  

```
docker run --rm -it --env-file .env walkamileorg/walkamile-backend:staging
```
- You may run the frontend container via:  
```
docker run --rm -it walkamileorg/walkamile-frontend:staging
```
## Openshift
- First of all, you must connect to openshift. Obtain the login command from:
```
https://console-openshift-console.apps.ocp-test-0.k8s.it.helsinki.fi/
```
- Run the command in your terminal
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

- For the frontend pod, use this one instead:
```
oc port-forward pod/walkamile-frontend 5173:5173
```
### Tests
- You may run the tests via:
```
invoke test
```
You can also add a flag at the end of the command to test something specific. The available flags are `--frontend`, `--backend` and `--e2e`

### Lint
- Lint can be run via:
```
invoke lint
```