This event occurs whenever an alarm starts, or once an alarm is closed.

The following fields are included:

*   `alarmConditionDescription` \- The contents of the Condition Criteria column on the condition list table. See the figure, The Alarm Detection in .
    
*   `alarmDescription` \- The contents of the Description text-box in the Alarm Detection configuration. See the figure, The Alarm Detection in .
    
*   `alarmDetectionName` \- The name by which the alarm detection is saved.
    
*   `alarmId` \- The unique number that the system uses to identify saved configurations.
    
*   `alarmModifier` \- The user that closes the alarm.
    
*   `alarmModifierComment` \- The annotation that the user enters when closing the alarm.
    
*   `alarmSeverity` \- See Severity in the figure, The Alarm Detection in .
    
*   `alarmSeverityForSNMP` \- A numeric representation of alarmSeverityForSNMP.
    
*   `alarmState` \- Open or Closed.
    
*   `alarmSupervisedArea` \- A configuration that is supervised by the alarm that occurred. Note: Marked with a red check symbol on the Web Interface.
    
*   `alarmSupervisedObject` \- The specific object within the alarmSupervisedArea that is guarded by the alarm that occurred.
    

**Fields inherited from the Base event**

The following fields are inherited from the Base event, and described in more detail in :

*   `category`
    
*   `contents`
    
*   `eventName`
    
*   `origin`
    
*   `receiveTimeStamp`
    
*   `severity`
    
*   `timeStamp`