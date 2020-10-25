# Challenges:

## Algorithm
The biggest challenge was to determine the dispatch algorithm given the time sequence.  I resolved to sticking to a simpler set of rules and keep the overall structure of the application complex as opposed to the opposite.  Basically after the time sequence is generated, each call is considered in sequence.  For each call, the closest elevator to that call is evaluated then sent to the floor to complete the pickup.  The downside to this being that for the first few runs are all generally handled by one elevator leaving the other two elevators sitting in the lobby.

## Lognormal Distribution
I had a hard time understanding the concepts behind lognormal distribution and the npm packages I found required a lot of configuration with terms that I was not familiar with (mu, sigma, etc).  So I decided to default to Javascript's Math.random() constrained within a range. 


# Relaxed Requirements:

## Random Function Seeding 
I found a package that actually seeds Math.random() on a project global scale and had it working in the terminal before adding a frontend.  For some reason this stopped working when I added my frontend work.  Looking to debug this soon.

## Lognormal Distribution of Passengers
As I mentioned above I had a very difficult time trying to figure out how to configure a lognormal distribution particularly within the given range.  I would imagine with another week of work on this I could have it figured out.  But due to time constraints unfortunately did not have time for this rabbit hole :)

## Passenger Maximum
In order for the passenger maximum to truly be of consequence for my implementation I would first need to figure out asynchronous calls to the elevators for time efficiency. I would also need to find a way to double back in the time series for any passengers that may have been left behind on a previously called floor.  At the moment my algorithm works through the time series iteratively.  I suspect a two pointer technique could come in handy.


# Future Refactors:

As I was researching different ways that real elevator systems operate I realized that I would have to somehow make the calls to the elevators asynchronous.  I also would like to somehow simulate pick up and drop off in real time.  I would imagine setting the elevator call functions with some sort of dynamically configured setTimeout() could be a way to accomplish this.  

I also would like to add a feature where you can switch between different algorithms to see the difference between implementations.  Some systems already utilize this sort of functionality for different times of the day in consideration of passenger load, energy output, wait time, etc.