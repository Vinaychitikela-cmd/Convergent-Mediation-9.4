To keep the GUI from slowing down, the maximum number of UDR (User Data Record) entries shown is set to 100,000. If you want to change this limit for the platform instance, you can do it by updating the `mz.ecs.max.udr.search` setting in the `platform.conf` file.

**Example** **\- Setting the Property mz.ecs.max.udr.search to 10000**

/pico:platform/val:config.properties.mz.ecs.max.udr.search 10000\]\]>note

**Note!**

For faster and more concise search results, you can set this property to a lower value. However, increasing it beyond the default value may lead to poor performance. This property only affects UDR inspections, not batches.

**Note!**

For faster and more concise search results, you can set this property to a lower value. However, increasing it beyond the default value may lead to poor performance. This property only affects UDR inspections, not batches.