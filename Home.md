Welcome to the fleece wiki! yay

Path A: Code that runs on the client

1. let's talk to amazon- how many lambda workers can I run?
   a. bring in tls from stagecast
   b. bring in http support classes from proleptic
   c.-1 use the SHA-256 from ssl to make a SHA-256 function
   c. do the amazon request signing properly
   d. make the damn api call
2. invoke the lambda function
3. create a lambda function

Path B: Code that runs on the lambda worker

1. create a statically linked binary
2. figure out how to make a bootstrap program
3. bootstrap program talks to amazon to get an invocation
4. logging to SQS