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