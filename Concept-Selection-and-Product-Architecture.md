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
## Design 1

![img_20190220_143344](https://user-images.githubusercontent.com/46936323/53087102-658bba80-352c-11e9-89a2-2f0df25d060d.jpg)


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



## Step-1: Creation of functional Structure
![Screenshot (37)](https://user-images.githubusercontent.com/46936323/57353349-ccad2880-7185-11e9-8e77-3ec1108ff3a8.png)
 



### Associated functions and sub-systems


![Screenshot (38)](https://user-images.githubusercontent.com/46936323/57353359-d3d43680-7185-11e9-9c4f-364f3db4613c.png)


| SL.No | Subsystem    |
|-------|--------------|
| 1.    | Coding       |
| 2.    | Mechanism    |
| 3.    | Notification |

Identify interactions between sub systems
What All interactions to be considered:
1.	Material Interactions: Gesture controlled Shafts and bumpers are used to hit the ball.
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
 ![Screenshot (39)](https://user-images.githubusercontent.com/46936323/57353363-d6cf2700-7185-11e9-909b-bb8895b4539c.png)

