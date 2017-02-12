# Integration Server:

http://pact.int.skysail.io/

# Production Server:

http://pact.skysail.io/ (not active yet)

# Download (Pact Server)

http://downloads.skysail.io/skysail/products/pact/

(download **jar** and run)

# API (Swagger)

http://swagger.skysail.io/?url=http://pact.int.skysail.io/pact/v1/_swagger?media=yaml

# current endpoints (without authentication):

@Get default pact - http://pact.int.skysail.io/pact/v1/pact?media=json 

@Get next turn    - http://pact.int.skysail.io/pact/v1/turn?media=json

@Post confirmation - http://pact.int.skysail.io/pact/v1/confirmations/

@Get confirmations - http://pact.int.skysail.io/pact/v1/confirmations?media=json

# CI

http://jenkins.twentyeleven.de/

# Sonar

http://sonar.twentyeleven.de
