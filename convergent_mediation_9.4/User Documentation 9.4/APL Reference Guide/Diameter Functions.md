The functions described below are used  for setting the value of the Diameter AVP Origin-State-Id. The Diameter Stack agent has a corresponding MIM value named Origin State Id MIM value. For further information about the MIM values, see Diameter Stack Agent Input/Output Data and MIM in the Desktop User's Guide.

The following functions for Diameter described here are:

1

diameterSetOriginStateId
========================

The diameterSetOriginStateId function sets the value for the Origin State Id. This can be called in the initialize block to replace the default initialization value.

**Parameter**

**Description**

`DiameterStackName`

The name of the Diameter Stack agent for which you want to set the Origin State Id.

`newValue`

The new value that you want to set instead of the default initialization value.

diameterIncrementOriginStateId
==============================

The diameterIncrementOriginStateId function increments the value for the Origin State Id.

**Parameter**

**Description**

`DiameterStackName`

The name of the Diameter Stack agent for which you want the Origin State Id to be incremented.

diameterGetOriginStateId
========================

The diameterGetOriginStateID function gives the same value as accessing the MIM value.

**Parameter**

**Description**

`DiameterStackName`

The name of the Diameter Stack agent for which you want to get the Origin State Id.