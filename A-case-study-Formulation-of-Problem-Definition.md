### Need statement: Automatic Stamping Machine
### Where will the solution be used?: Small scale pharmaceutical company

## Users for the solution
1. Client
1. Worker
### **USER 01: Client**
|Question|Answer|Obj|Cons|Fun|
|--------|------|---|----|---|
|1. How many bottles do you want to stamp per minute?|It should stamp 1 bottle per time||✓||
|2. How many bottles do you want to stamp per day?|It should stamp 100 bottles per day||✓||
|3. How many bottles do you want to stamp simultaneously?|It should stamp 1 bottle at a time||✓|| 
|4. How the machine should be?|It should be durable|✓|||
|5. What is the size of the machine do you expect?|It should be 1.5x1.5x1.5 feet||✓||
|6. How the machine should look like?|It should be compact and also durable|✓|||          
|7. How much can you pay for this machine?|I can pay up to ₹4000||✓||
|8. Do you want an alert sound after each bottle is stamped?|Yes it should alert after each stamp is done|||✓|
|9. What other feature should include in the machine?|It should sense the bottle and stamp on it correctly|||✓|
 
### **USER 02: Worker**
|Question|Answer|Obj|Cons|Fun|
|--------|------|---|----|---|
|1. How the visibility of the stamp should be?|It should be dark and clearly visible|✓|||
|2. How should be the interface of the machine?|It should be user friendly |✓|||
|3. What should be the weight of the machine?|It should be light weight||✓||
|4. Will the machine be an open or closed system?|It should be an open system||✓||
|5. What should be the size of the machine?|It should be 1.5x1.5x1.5 feet||✓||
|6. How many hours should it work per day?|It should work for 6 hours per day|||✓|
|7. For how much money do you want the machine?|For up to ₹4500||✓||
|8. What additional features do you want in the machine?|It should count each stamped bottle|||✓|

# Engineering Exploration
## Listing Objectives, Constraints, Functions
### 01. Objectives
|Sl.No|List of objectives|User group|Write(Common, unique, contradictory)|
|-----|------------------|----------|------------------------------------|
|01|The machine should be user friendly|Pharma industry|Unique|
|02|The machine must be safe to use|Client|Common|
|03|The machine should be compact|Client|unique|

### 02. Constraints
|Sl.No|List of Constraints|User group|Write(Common, unique, contradictory)|
|-----|------------------|----------|------------------------------------|
|01|The machine can stamp 1 bottle at a time|Client|Common|
|02|The size of machine should be 1 cubic|Pharma|Contradictory|
|03|The price of machine should not exceed 5000 rupees|Pharma|Contradictory|
|04|The machine can stamp on 20 bottles on each refill|Client|Unique|
|05|The size of machine should be 2x2x2 feet|Client|Contradictory|
|06|The price of should not exceed 10000 rupees|Client|Contradictory|

### 03. Functions
|Sl.No|List of Functions|User group|Write(Common, unique, contradictory)|
|-----|-----------------|----------|------------------------------------|
|01|Alert after each stamp|Pharma|Common|
|02|Sense the bottle and stamp|Pharma|Common|

                                                     PROBLEM DEFINITION

Objective:
          Design an automatic stamping machine for small scale (bottle manufacturing)industry that is user friendly and safe to use. The machine should be compact and durable.

Constraints:
            The machine must not exceed 1.5 cubic feet and should be able to stamp one bottle at a time. And budget to build it should not exceed Rs4500. The machine should at least stamp 20 bottles on each refill.

Functions:
          The machine should sense the position of the bottle and then stamp it. The machine should alert the user after each stamp. And it should also count each stamped bottle. 
