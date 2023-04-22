## Predicting maintenance

First step of any good ML model is data, and for accurate predictions, huge amounts of data is required.

### Data collection: 
Collecting data on service intervals, kilometers driven, fuel consumption, and driver dynamics for a representative sample of vehicles in the fleet.

### Feature engineering: 
Collected data will be used to engineer features that can be used to train the machine learning model. 
Examples of features could include average kilometers driven per day, average fuel consumption per kilometer, and a driver dynamics score based on factors such as sudden acceleration or harsh braking.

### Model selection:
Before launch, the software has to have a setup model, a default prediction range, where there are still no inputs from the users, and still valid prediction made from only one service interval input.
