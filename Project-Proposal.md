# FlightDelayPredictor

### FlightDelayPredictor uses machine learning to make a prediction on average delay time for a user inputted flight. Based on that prediction, it can then advise the user whether or not they should search for a different flight.

## Background and Overview

Booking flights can be a stressful process as it is. Traveling can become that much more stressful when you have to worry about flight delays and close connections. FlightDelayPredictor seeks to help solve that problem by utilizing machine learning based on US flight data from the last 30 years to make predictions on the likelihood of flight delays, and average delay times.

The project can be broken out into multiple levels of activity:
  * Creating/cleaning a training dataset
  * Building the learning model through multiple Python data analysis libraries (SKLearn)
  * Creating a clean and stylish frontend to accept and display the model's predictions

## Functionality & MVP

  - [ ] Create and clean out a training dataset of flights, with each flight entry holding several different variables (departure city, destination, airline, time, etc.)
  - [ ] Build a model that makes predictions on likelihood of a delay on a given flight, and if so, the average delay time.
  - [ ] Having a frontend interface consisting of a flight input form, and then rendering a graph of predicted delay time for that particular flight.

#### Bonus Features

  - [ ] The option to add connecting flights / round trip flights.
  - [ ] Integrating the Sky Scanner flight API to allow the user to search for particular flights and output suggest flight based on both delay likelihood and price. Include links to purchase selected flights.
  - [ ] Integrate a weather to add weather data to our model.

## Technologies
  ##### Backend: Python/Django
  ##### Frontend: React/JavaScript/D3.js

#### Creating and training our prediction model
  + ##### Cleaning our dataset
    + We will use the Bureau of Transportation Statistics (BTS) for our training and testing dataset. Their dataset holds information on all domestic flights since 1987. We will have to clean this dataset for extraneous and null values before we can use it for our model.

  + ##### Creating our model
    + We will construct our model using Python and several Python data analysis libraries. We will use Pandas to extract and clean our dataset, and SKLearn for analyzation. With this model, we will then be able to build out the rest of the backend with Django.

  + ##### Backend
    + Our backend will be in Django and handle passing the user flight input from the frontend to our prediction model. I will then send the results back to the frontend.

#### Frontend/UX
  + ##### Creating an input form
    + We will use ReactJs to build a stylish and navigable flight input form. Because we are asking the user to input flight data rather than search for a flight, we want to make this process as simple as possible.

  + ##### Displaying prediction results fetched from our model on the backend
    + We will utilize D3.js to render a graph displaying the predicted delay (on a bell curve?). As well as a percentage chance of a delay and a recommendation on whether or not the user should book the flight based on that.

## Weekend work
  - Clean out our dataset.
  - Complete a python machine learning tutorial.
  - Complete a Django tutorial and lay out the skeleton for the bakend.
  - Complete a D3.js tutorial.
  - Research machine learning in Python.

## Group Members and Work Allocation
  **Don Kim**, 
  **Jeff Jordan**, 
  **Edan Lewis**, 
  **Christine Song**

### Day 1
  TBD