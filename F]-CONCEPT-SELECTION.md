# * LIST OF IDENTIFIED AND PRIORITIZED OBJECTIVES:
1. Safety
2. Portable
3. Ecofriendly
4. Userfriendly

# ASSIGN WEIGHTAGE FOR IDENTIFIED OBJECTIVES:
| Sl.no | Objectives | WEIGHTAGE |
|-------|---------|---------|
| 1. | Safety | 9 |
| 2. | Userfriendly | 6 |
| 3. | Ecofriendly | 4 |
| 4. | Portable | 3 |

# PUGH CHART:
| OBJECTIVES | WEIGHTAGE | CONCEPT DESIGN 1. | CONCEPT DESIGN 2. | CONCEPT DESIGN 3. | CONCEPT DESIGN 4. |
|---------|----------|---------|---------|--------|----------|
| Safety |  9 | ++ | DATUM  | ++ | - |
| Userfriendly | 6  | ++ |  DATUM  | + | - |
| Ecofriendly | 4  | ++ | DATUM   | ++ | ++ |
| Portable | 3  | ++ | DATUM | - | + |
| + Score |  | 44 |---| 32 | 11 |
| - score |   | 0 |---| 3 | 15|
| Total |   | 44 |---| 29 | -4 |

# JUSTIFICATIONS:
| Concept design No. | Objective | Score given | Justification |
|--------|--------|--------|-------| 
| 1. | Safety | 18 |   |
|  | Userfriendly | 12 |  |  
|  | Ecofriendly | 8 |  |
|  | Portable | 6 |   |
| 2. | Safety |---|---|
|   | Userfriendly |---|---|
|   | Ecofriendly |---|---|
|   | Portable |---|---|
| 3. | safety | 18 |  |
|  | Userfriendly | 6 |  |
|   | Ecofriendly | 8 |  |
|   | Portable |-3 |   |
| 4. | Safety | -9 |   |   
|   | Userfriendly | -6 |  |
|  | Ecofriendly | 8 |   |
|   | Portable | 3 |   |

#Selected design is Concept Design 1

##CLUSTERING OF SUB-FUNCTION AND FUNCTIONS IN TO SUBSYSTEM IN FUNCTIONAL TREE:
![](https://github.com/G-division-2019-2020-odd/Repo-15/blob/master/CORRECT%20FUNCTION%20TREE.png)

# IDENTIFIED LIST OF SUBSYSTEMS:
| Sl no. | Subsystem name |
|-------|-----------|
| 1. | Carving |
| 2. | Cleaning |
| 3. | Notifications |

# SYSTEM INTERACTION  DETAILS TABLE ( FOR ALL SUBSYSTEMS )

## INTERACTION DETAILS:
### Material interactions:
Solids, liquids and gases that flow from one subsystem to next.

### Energy interactions:
Energies that must be transmitted or shielded between subsystems.

### Data interactions:
Signals (tactile, acoustic, electrical, visual, etc.) that must processed from one subsystem to the next.

### Spatial interactions:geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the subsystems

##         CARVING
 
| Interactions | Cleaning | Notifications |
|---------|----------|----------|
|Energy interaction | no | no |
|Data interaction | yes | yes | 
|Material interaction | yes | no |
|Spatial interaction | yes | yes | 

##       CLEANING
 
| Interactions | Carving | Notifications |
|-------|----------|-------|
| Energy interaction | no | no |
| Data interaction | yes | yes  |
| Material interaction | yes  | no |
|  Spatial interaction | yes | yes |

##      NOtifications

| Interactions | Carving | Cleaning |
|-------|-------------|----------|
| Energy interaction | no | no |
| Data interaction | yes | yes |
| Material interaction | no | no |
| Spatial interaction | yes | yes |

 
   
