# ICP-2

### NAME: Yerranagula Venkata Sai teja
### CLASS ID: 58
### PARTNER: Aashish Thota
### PARTNER'S CLASS ID: 51

## Aim Of The Tutorial:
Creating a single page application using bootstrap framework which has two fields State Code and City Name. When those values are submitted it should display the weather details of the city like Temperature and weather conditions for the next 5 hours.

## Technologies Used:
* Html
* Css
* Bootstrap
* Angular JS
* AJAX

## Input Parameters
We need to provide two inputs:
1) City
2) State Code

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_2/weather_1.PNG)

## Output
When we provide the details and we click on submit, we will get the output with weather conditions for the next 5 hours at a given place.

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_2/weather_2.PNG)

The image below shows the weather prediction at kansas city, missouri for the next 5 hours.

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_2/weather_3.PNG)

## Some Examples
Below are some examples when we ran our application for different states and cities.

1) Branson, Missouri(MO)

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_2/branson_city.PNG)

2) San Francisco, California(CA)

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_2/San_francisco.PNG)

3) Columbia, Missouri(MO)

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_2/columbia.PNG)

## Working Of the Application
* We created a basic html page with two fields: City and State Code. We also added a submit button.
* To make the button functional, we used angular JS.
* We used $http parameter to read data from server and then we used get service to obtain the weather details of the given state and city using an API.


## Code Snippets

![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_2/code_1.PNG)
![](https://github.com/saiteja1015/CS5551_10-2_ICP/blob/master/ICP_2/code_2.PNG)

## References:
* CS5551 Tutorial-2
* Google
* https://jsfiddle.net/meghanagabhushan/t0fn3a6h/
* https://www.w3schools.com/
* https://www.tutorialspoint.com/angularjs/angularjs_overview.htm
* https://api.wunderground.com/

### My Partner's Wiki Page: https://github.com/AashishThota/cs5551_10-2_ICP/wiki/ICP-2-documentation 