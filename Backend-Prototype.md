# Integration Server:

http://pact.int.skysail.io/

GET Pact Endpoint: http://pact.int.skysail.io/pact/v1?media=json

# CI

http://jenkins.twentyeleven.de/

# Sonar

http://sonar.twentyeleven.de


Available at /dev/backend

Unzip, start with "java -jar pact.jar".

Current enpoints (without Authentication):

@Get default pact - http://localhost:2020/pact/v1/pact?media=json 
@Get next turn    - http://localhost:2020/pact/v1/turn?media=json

stop backend with "stop 0"