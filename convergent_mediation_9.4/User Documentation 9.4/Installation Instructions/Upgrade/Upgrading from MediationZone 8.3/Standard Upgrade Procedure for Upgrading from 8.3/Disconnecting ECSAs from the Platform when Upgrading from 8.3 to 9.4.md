By disconnecting ECSAs, business critical realtime workflows can continue running during the Platform upgrade, minimising downtime and ensuring uninterrupted processing.

To Disconnect ECSAs

1.  Before Upgrading the Platform:
    
    *   Disconnect the ECSAs from the Platform with command:  
        It is recommended to save a list of the disconnected ECSAs to be used after the upgrade is done. These ECSA processes will be stopped right before the newly upgraded are started.
        
    *   disconnect \]\]>

*   After disconnection, the ECSA status will appear as unreachable:
    
*   *   While disconnected, ECSAs may still attempt to communicate with the Platform, resulting in failed attempts and warning messages in the log files (e.g., `"No open connection to <Platform host>"`). These warnings can be ignored.
        
*   It is recommended to continuously monitor the pico log files for ECSAs using:
    
*   \]\]>
*   Workflows running on disconnected ECSAs will continue to operate, however, their state in Execution Manager will be displayed as Unreachable since the Platform can no longer track their status.
    

2.  After Platform Upgrade:
    
    *   After the Platform upgrade is complete and restarted, workflows running on ECSAs will no longer appear in the Execution Manager, and the ECSA status will be shown as not-started in pico-view.
        
    *   However, the workflows will continue running on ECSAs. Do not restart ECSA, as this will cause the workflows to stop.
        
    *   Proceed to upgrade Execution Container.