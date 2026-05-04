If you require connections to the Python Connector agent from an exploration tool to be made using SSL, you need to provide an SSLContext when connecting, such as in the example below:

) ctx.load\_cert\_chain(certfile=, keyfile=) agent = mzconnector.connect(, , ctx)\]\]>

_Example of connecting to the Python Connector agent from a Jupyter Notebook using SSL_

**Hint!**

If you use `keytool` to create a self-signed CA certificate, use the command line option `-ext BC=ca:true` for the certificate to be accepted by Python.