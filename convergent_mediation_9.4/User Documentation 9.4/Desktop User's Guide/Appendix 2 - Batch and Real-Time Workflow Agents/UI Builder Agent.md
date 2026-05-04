This section describes the UI Builder agent.

The UI Builder agent receives HTTP requests from client applications and responds with an HTML page that can be built from the Analysis agent.

This Agent provisions the creation of customized user interfaces without the HTML code. With the UI Builder agent and UI Builder components, you can create HTML pages to be viewed in a Web browser. To view a page created using UI Builder you must log in with a MediationZone user having write access to the UI Builder.

The agent produces the `UI Cycle UDR`, which contains both request and response fields. The request fields of the UDR include the header, method, body, and client resource URI. After the Analysis agent has processed the request, the UI Builder agent receives the `UI Cycle UDR` back, which includes the original request as well as the response.

_Workflow containing a UI Builder Agent_

The Agent uses HTML code with the [Bootstrap](https://getbootstrap.com/) library to create responsive pages and [Font Awesome](https://fontawesome.com/) to easily present icons. The Font Awesome library requires internet access, but if no internet access is available, the [Line Awesome](https://icons8.com/line-awesome) library can be used instead.

**Example - Create an empty page using the UI Builder agent without APL code in the Analysis Agent.**

1.  Configure the UI Builder agent as shown:
    

_UI builder configuration_

2.  Add the following APL code to the Analysis Agent and then draw a route back to the UI Builder Agent:
    
3.  Start the workflow and navigate to `localhost:8089` using a Web browser. You will see the following page:
    

_localhost:8089 login page_

4.  Once you log in with a user having access to the agent, you will see the following page:
    

_Home page localhost:8089_

* * *

This section contains the following subsections: