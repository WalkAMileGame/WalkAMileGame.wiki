## Sprint practices

* Remote dailies on mondays and wednesdays at 10:00
* Group meetings on thurdays at 12:00
* Client meeting every two weeks on wednesdays
* Retro and pulse and sprint planning after client meeting
* User stories are logged into product backlog and assigned
* Tasks are logged into sprint backlog and assigned

## Defenition of Done
* The code is tested with unittests and e2e
* All tests pass 
* The tests are automatised
* The code is merged into main
* The new code is integrated and staged 
* The code is good quality
* The acceptance criteria is written into user story

## Customer meeting documentations and agendas
Find them [here](https://github.com/WalkAMileGame/WalkAMileGame/tree/main/documentation/customer_meetings)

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



