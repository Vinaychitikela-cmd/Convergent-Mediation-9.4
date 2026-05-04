Create the real-time workflow. In this guide we will use Pulse agents to simulate sales data coming from three different sources, EMEA, AMERICAS, and APAC.

22truenonelisttrue

Add Pulse Agents and Analysis agent
-----------------------------------

Add three Pulse agents and an Analysis agent.

_Workflow - Pulse Agents_

Configure the Pulse agents as follows:

*   AMERICAS will send 1000 TPS -  Set **Time Unit** to **MILLISECONDS** and **Interval** to **100**
    
*   EMEA will send 500 TPS - Set **Time Unit** to **MILLISECONDS** and **Interval** to **200**
    
*   APAC will send 250 TPS - Set **Time Unit** to **MILLISECONDS** and **Interval** to **400**
    

To be able to identify the data, set the data to the region name. 

_Pulse agent configuration_

The Pulse agents only sends us a simple event containing the name of the region, the other data that will be used in the KPI calculations are generated in the connected Analysis agent.

In the Analysis agent, click on the **Set to Input** button beneath **UDR Types** and paste the APL code below to create the input to KPI Management.

### **APL code**

americas = listCreate(string, "US", "Canada", "Mexico", "Brazil", "Argentina", "Cuba", "Colombia"); list emea = listCreate(string, "Sweden", "UK", "Portugal", "Italy", "France", "Germany", "Norway", "Spain", "Finland", "Denmark"); list apac = listCreate(string, "India", "China", "Japan", "Thailand", "Australia", "Indonesia", "Malaysia","South Korea"); consume { // create KDR - the input for the KPI CLusterIn agent kpimanagement.KDR kdr = udrCreate(kpimanagement.KDR); // The KDR has a type field - we set this to the value we had for our data type in the model kdr.type = "sales"; // It also has a timestamp field - lets populate that from the current time but using seconds. kdr.timestamp = dateCreateNowMilliseconds() / 1000; string region = baToStr(input.Data); // the data in our use case (country, city, amount) we will put in the values field of the kdr. map sales = mapCreate(string,any); mapSet(sales, "region", region); // lets create a random amount between 1 and 1000 int amount = randomInt(1000); // set amount and city depending on the region if (region == "AMERICAS") { mapSet(sales, "amount", amount \* 1.25d); mapSet(sales, "country", randomCountry(americas)); } else if (region == "EMEA") { mapSet(sales, "amount", amount \* 1.0d); mapSet(sales, "country", randomCountry(emea)); } else if (region == "APAC") { mapSet(sales, "amount", amount \* 0.65d); mapSet(sales, "country", randomCountry(apac)); } else { mapSet(sales, "amount", 0.0d); mapSet(sales, "country", "UNKNOWN"); debug("Unknown region:" + region); } kdr.values = sales; udrRoute(kdr); } // pick a random country from a list string randomCountry(list countries) { int index = randomInt(listSize(countries)); return listGet(countries, index); }\]\]>

Adding KPI Agent
----------------

Add a KPI agent and configure it to use the KPI profile that you created in Configure Service Model. Set **Delay** to **0**.

_Workflow - KPI agent_

_KPI agent configuration_

Adding an Analysis Agent for Debug
----------------------------------

Add another Analysis agent for debugging of the KPIs. 

_Final workflow configuration_ 

In the Analysis agent, click on the **Set to Input** button beneath **UDR Types** and paste the APL code below to the Analysis agent. Save the workflow.

### **APL code**

kpis = input.kpiOutputUDRs; // loop the KPIs and debug string dateStr = ""; for (int i = 0; i < listSize(kpis); i++) { kpimanagement.KPIOutput kpi = listGet(kpis, i); dateToString(dateStr, dateCreateFromMilliseconds(kpi.periodStart \* 1000), format); debug("Period start: " + dateStr + ", instance: " + kpi.instancePath + ", KPI: " + kpi.kpi + ", Value:" + kpi.value + ", Samples: " + kpi.sampleCount); } }\]\]>