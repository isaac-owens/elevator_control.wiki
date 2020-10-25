Challenges:

The biggest challenge was to determine the dispatch algorithm given the time sequence.  I resolved to sticking to a simpler set of rules and keep the overall structure of the application complex as opposed to the opposite.  Basically after the time sequence is generated, each call is considered in sequence.  For each call, the closest elevator to that call is evaluated then sent to the floor to complete the pickup.  Due to constraints on time I did not 

Relaxed Requirements:

Future Refactors: