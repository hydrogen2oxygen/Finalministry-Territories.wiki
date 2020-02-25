# Use your own keystore for learning purpose

Create a PKCS12 keystore outside of the project folder:

    keytool -genkeypair -alias tomcat -keyalg RSA -keysize 2048 -storetype PKCS12 -keystore keystore.p12 -validity 3650 -storepass password

Create a new property file outside of the project folder (in order to be able to pull the newest version from git and don't run into merge problems):

    vim finalministry.properties

    server.port=8443
    
    server.ssl.key-store-type=PKCS12
    server.ssl.key-store=keystore.p12
    server.ssl.key-store-password=password
    server.ssl.key-alias=tomcat
    
    security.require-ssl=true

Then run the spring boot application with the following parameters:

    java -jar Finalministry-Territories/target/finalministry-territories-1.0.jar --spring.config.location=finalministry.properties

# Use an official certificate
Install certbot and use letsencrypt certificate:

    sudo apt-get update
    sudo apt-get install software-properties-common
    sudo add-apt-repository universe
    sudo add-apt-repository ppa:certbot/certbot
    sudo apt-get update
    sudo apt-get install certbot
    sudo certbot certonly --webroot

Finally transform a *.pem into a p12 and use this instead of your own created keystore. Go to the directory where your letsEncrypt certs are stored and execute openssl:

    openssl pkcs12 -export -in fullchain.pem -inkey privkey.pem -out keystore.p12 -name tomcat -CAfile chain.pem -caname root

# authbind for dedicated linux user
Never use a root user for your server application.

    sudo apt-get update -y
    sudo apt-get install -y authbind

    sudo touch /etc/authbind/byport/443
    sudo chmod 777 /etc/authbind/byport/443
    
    su myNewUser
    authbind --deep java -jar SomeServer.jar

More to read:
* [How to enable HTTPS in a Spring Boot Java application](https://www.thomasvitale.com/https-spring-boot-ssl-certificate/)
* [Spring Boot Secured By Let's Encrypt](https://dzone.com/articles/spring-boot-secured-by-lets-encrypt)
* [certbot instructions](https://certbot.eff.org/lets-encrypt/ubuntuxenial-other)
* [Allow non-root process to bind to port 80 and 443?](https://superuser.com/questions/710253/allow-non-root-process-to-bind-to-port-80-and-443)