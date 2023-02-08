* Famille: TDD
* Langage: Java
* Package: com.ntatc.katas.lift

Ce kata permet d'aborder l'approche TDD avec un sujet ludique : programmer l'algo d'un ascenseur avec une représentation graphique en SWING.

### Le programme :

* affiche une représentation d'un ascenseur, des boutons d'appels (intérieurs et extérieurs)
* les commandes de boutons ne provoquent rien pour l'instant

### L'exercice est :

* de faire bouger cet ascenseur avec une approche petits pas en TDD

### Solution

Solution avec un ascenseur fonctionnel mais sans l'affichage de la direction et sans optimisation de parcours d'étage: https://github.com/ntdc/tech_dojos/tree/solution/lift/step1

### Step by step en suivant les TU de la solution

1. givenStartFloor1WhenGetCurrentFlowThenFloor1IsReturned

```
	private int currentFloor;
	public LiftController(int startFloor) {
	  this.currentFloor = startFloor;
	}

	public int getCurrentFloor() {
	  return currentFloor;
	}
```


2. givenNewCallWhenGetNextCallsThenCallIsPresent
```
	private List<Call> nextCalls = new ArrayList<>();

	public List<Call> getNextCalls() {
	   return nextCalls;
	}

	call(): 
	nextCalls.add(call);
```

3. givenFloorWhenCallFromTheSameThenOpenDoor
```
	call():
	if (currentFloor == call.getFloor()){
	   return of(LiftEngineCommand.OPEN_DOORS);
	}
```

4. givenCallFromAboveWhenCallThenMoveUp
```
	call():
	if (currentFloor < nextCalls.get(0).getFloor()) {
            return of(LiftEngineCommand.GO_UP);
        }
```

5. givenCallFromBellowWhenCallThenMoveDown
```
	call():
	...
	else {
           return of(LiftEngineCommand.GO_DOWN);
        }
```

6. givenMovingUpCallWhenOnFloorThenFloorIsAscending
```
	onFloor(): 
	if (nextCalls.get(0).getFloor() > currentFloor) {
           currentFloor++;
        }
```

7. givenMovingDownCallWhenOnFloorThenFloorIsDescending
```
	onFloor(): 
	...
	} else {
	   currentFloor--;
	}
```

8. givenCallFloor1WhenOnFloor1ThenOpenDoor
```
	onFloor(): 
	if (nextCalls.get(0).getFloor() == currentFloor) {
	    log.info("Opening doors");
	    return LiftEngineCommand.OPEN_DOORS;
	}
```

9. givenMovingUpWhenFloorNotReachedThenKeepsGoUp
```
	onFloor(): 
	if (currentFloor < nextCalls.get(0).getFloor()) {
          return LiftEngineCommand.GO_UP;
        }
```

10. givenMovingDownWhenFloorNotReachedThenKeepsGoDown
```
	onFloor():
	...
	else {
           return LiftEngineCommand.GO_DOWN;
        } 
```

11. Refactoring avec création méthode depuis onFloor() -> extract méthode -> getLiftEngineCommand() 

12. givenTwoUpCallsWhenMovingThenMoveTwiceAndStop
```
	onDoorClose:
	  nextCalls.removeIf(call -> call.getFloor() == currentFloor);
      	  log.info("Remaining calls: " + nextCalls);
      	  if (nextCalls.isEmpty()) {
             return empty();
      	  }
      	  return of(getLiftEngineCommand());
```