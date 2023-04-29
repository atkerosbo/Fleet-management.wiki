## Predicting maintenance

First step of any good ML model is data, and for accurate predictions, huge amounts of data is required.

### Data collection: 
Collecting data on service intervals, kilometers driven, fuel consumption, and driver dynamics for a representative sample of vehicles in the fleet.

### Feature engineering: 
Collected data will be used to engineer features that can be used to train the machine learning model. 
Examples of features could include average kilometers driven per day, average fuel consumption per kilometer, and a driver dynamics score based on factors such as sudden acceleration or harsh braking.

### Model selection:
Before launch, the software has to have a setup model, a default prediction range, where there are still no inputs from the users, and still valid prediction made from only one service interval input.


This is all and well, but everyone knows theory is not practice.
At this moment, finding a simple yet reliable dataset to train the prediction model I found very hard.
Manufacturing a data set for now will sufice, the following parameters will be measured.

failure | Fuel Consuption per 100 km | Avarage RPM | Km on the Clock | Oil Pressure Warning | Battery Warning | vehicle_warning | Break Wear
0 | 18 | 3277 | 250333 | 1 | 0 | 0 | 1
0 | 15 | 1638 | 108819 | 1 | 0 | 1 | 0
0 | 19 | 2966 | 220996 | 1 | 0 | 0 | 1
0 | 19 | 3707 | 35373 | 1 | 0 | 1 | 0
0 | 14 | 3817 | 283921 | 1 | 1 | 0


