This wiki is the most up-to-date source of documentation, but there are also the folders:  
[Documentation](https://github.com/WalkAMileGame/WalkAMileGame/tree/main/documentation), and the [Customer meetings](https://github.com/WalkAMileGame/WalkAMileGame/tree/main/documentation/customer_meetings)

# User Instructions

## Installation
Clone the Repository
In the root of the project run:
```
Poetry install --no-root
```
Then:
```
eval $(poetry env activate)
```


## Run server
Use command:
```
invoke server
```
this runs the backend and frontend servers simultaniously using threading.
To run one or the other, decorators --backend and --frontend can be used.
```
invoke server --frontend
```


## Tests
To run unit and e2e tests use command:
```
invoke test
```


## Lint
Linting for can be done using command:
```
invoke lint
```
This affects backend/ and frontend/ folders.
To lint one or the other, decorators --backend and --frontend can be used.
```
invoke lint --frontend
```
