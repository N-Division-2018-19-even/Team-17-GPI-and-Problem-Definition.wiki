### Weightage

| Objectives              | Weightage |
|-------------------------|-----------|
| Durability              | 2         |
| Cost Efficiency         | 3         |
| Entertaining            | 6         |
| User Friendly           | 5         |
| Aesthetically Pleasing. | 4         |

PUGH CHART:
===========

| Objectives             | Objective weightage | Concept 3 | Concept 2 | Concept 1 | Concept 4 |
|------------------------|---------------------|-----------|-----------|-----------|-----------|
| Entertainment          | 6                   | \+        | Datum     | \++       | \+        |
| Cost Efficiency        | 3                   | \-        | Datum     | \+        | \-        |
| Durablity              | 2                   | \--       | Datum     | \-        | \--       |
| User Friendly          | 5                   | \+        | Datum     | \+        | \+        |
| Aesthetically Pleasing | 4                   | \-        | Datum     | \++       | \--       |
| Negative Score         |                     | 11        | 0         | 2         | 2         |
| Positive Score         |                     | 11        | 0         | 28        | 11        |
| Total Score            |                     | 0         | 0         | 26        | \-4       |


The best concept selected is Design Idea 1.

# Justification
## Concept 1

| Objectives             | Score Given | Justification                                                  |
|------------------------|-------------|----------------------------------------------------------------|
| Entertainment          | \++         | Due to gesture control this system will be more entertaining   |
| Cost Efficiency        | \+          | The components cost less than the Datum.                       |
| Durability             | \-          | Components are fragile compared to Datum                       |
| User Friendly          | \+          | Uses simple gestures compared to joystick in datum.            |
| Aesthetically Pleasing | \++         | It has curved structures which is more aesthetically pleasing. |

## Concept 2
| Objectives             | Score Given | Justification                                                  |
|------------------------|-------------|----------------------------------------------------------------|
| Entertainment          | Datum       | Datum                                                          |
| Cost Efficiency        | Datum       | Datum                                                          |
| Durability             | Datum       | Datum                                                          |
| User Friendly          | Datum       | Datum                                                          |
| Aesthetically Pleasing | Datum       | Datum                                                          |

## Concept 3

| Objectives             | Score Given | Justification                                                     |
|------------------------|-------------|-------------------------------------------------------------------|
| Entertainment          | \+          | Uses app which is less entertaining than Datum                    |
| Cost Efficiency        | \-          | The components cost more than the Datum.                          |
| Durability             | \--         | Components are fragile compared to Datum                          |
| User Friendly          | \+          | Uses app which is more user friendly than joystick in Datum.      |
| Aesthetically Pleasing | \-          | Plain structures which is less aesthetically pleasing than datum. |

## Concept 4

| Objectives             | Score Given | Justification                                                                   |
|------------------------|-------------|---------------------------------------------------------------------------------|
| Entertainment          | \+          | Uses hand or rope mechanism which is less entertaining than datum.              |
| Cost Efficiency        | \-          | The components costs more than the Datum.                                       |
| Durability             | \--         | Components are fragile compared to Datum.                                       |
| User Friendly          | \+          | Uses Rope or hand mechanism which is more user friendly than joystick in Datum. |
| Aesthetically Pleasing | \--         | Plain structures which is less aesthetically pleasing than datum.              

## Selected concept

![img_20190220_143344](https://user-images.githubusercontent.com/46936323/53080336-72091680-351e-11e9-91c8-cd4da6b1358a.jpg)

## Step-1: Creation of functional Structure
![screenshot 12](https://user-images.githubusercontent.com/46936323/52816031-43c2ab80-30c6-11e9-8669-42749b0ba0a7.png)
### Associated functions and sub-systems
![screenshot 15](https://user-images.githubusercontent.com/46936323/52816146-ac118d00-30c6-11e9-89a8-9d49e36c3779.png)

| SL.No | Subsystem    |
|-------|--------------|
| 1.    | Coding       |
| 2.    | Mechanism    |
| 3.    | Notification |

Identify interactions between sub systems
What All interactions to be considered:
1.	Material Interactions: Shafts and bumpers are used to hit the ball.

2.	Energy Interactions: mechanical energy that is used in hitting the ball and electrical energy that drives it.

3.	Data Interactions: information like storing if user data and gesture control to hit the ball.
4.	Spatial Interactions: Geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the sub systems.


## **System interaction details table**

## Subsystem 1

| Interaction          | Subsystem 2 | Subsystem 3 |
|----------------------|-------------|-------------|
| Data interaction     | 0           | 1           |
| Energy interaction   | 1           | 1           |
| Material interaction | 0           | 0           |
| Spatial interaction  | 0           | 0           |

 Justification:There is no 

## Subsystem 2

| Interaction          | Subsystem 1 | Subsystem 3 |
|----------------------|-------------|-------------|
| Data interaction     | 0           | 1           |
| Energy interaction   | 1           | 1           |
| Material interaction | 0           | 1           |
| Spatial interaction  | 0           | 1           |

## Subsystem 3

| Interaction          | Subsystem 1 | Subsystem 2 |
|----------------------|-------------|-------------|
| Data interaction     | 1           | 1           |
| Energy interaction   | 1           | 1           |
| Material interaction | 0           | 1           |
| Spatial interaction  | 0           | 1           |

## Functional tree V/s Hierarchy Components
 
![screenshot 17](https://user-images.githubusercontent.com/46936323/53079571-bf848400-351c-11e9-8d9a-20f80292f5b7.png)


