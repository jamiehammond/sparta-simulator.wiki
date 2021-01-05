The program models the growth of the company.

## Stage 1 Requirements:
* When the program starts, it should ask the user how long the simulation will run for. (In months or years).
* Trainees, which are randomly generated at regular intervals. (By default, 20-30 new trainees are generated every month after the 2nd month.)
* Training centres, which are generated at regular intervals. (By default, 1 new training centre is generated every 2 months.)
* Some aspect of time must be monitored - the program should tell us how many months have elapsed in the simulation.
* Time in the simulation should be modeled by real time in a consistent way. (By default, 1 second in real time = 1 month in simulated time.)
* Each training centre can hold a maximum number of trainees. (By default, this is 100 trainees.)
* Each training centre takes a random number of trainees every month. (By default, this is 10-20 trainees.)
* When trainees are generated, each one will randomly join a training centre if there is space available. 
* If a training centre is full when a trainee tries to join it, they should instead join a new centre.
* If all training centres are full, then the trainee joins a waiting list.
* When space becomes available in a training centre, trainees from the waiting list are prioritised over newly generated trainees.
* At the end of the simulation, output should show:
    * Number of open centres
    * Number of full centres
    * Number of trainees in training
    * Number of trainees on the waiting list

## Stage 2 Requirements:
* Richard will now check centres each month. If a centre has under 25 trainees, it will close.
    * The trainees in the closed training centre will be randomly moved to another suitable centre.
* The simulation will now offer a choice of output modes:
    1. The output is shown every month.
    2. Output is only shown at the end of the simulation.
* When a new Trainee is created, they are randomly assigned a new course type, which can be one of the following: Java, C#, Data, DevOps or Business.
* When a new centre is opened, one of the following will be randomly chosen:
    1. **Training Hub**: If this centre is chosen, 3 of them can be opened. Can train a maximum of 100 trainees.
    2. **Bootcamp**: For the Richard check, this centre can remain open for up to 3 months rather than just 1. Only 2 Bootcamps can exist at any one time. Can train a maximum of 500 trainees.
    3. **Tech Centre**: Only teaches one course per centre - therefore can only hold trainees of that course type. Can train a maximum of 200 trainees.
* The simulation should now report on the following: 
    * The simulation should report on the following:
    * Number of open centres (breakdown for each type)
    * Number of closed centres (breakdown for each type)
    * Number of full centres (breakdown for each type)
    * Number of trainees currently training (breakdown for each type)
    * Number of trainees on the waiting list (breakdown for each type)