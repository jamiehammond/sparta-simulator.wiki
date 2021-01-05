The program models the growth of the company.

The simulation has the following features:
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

