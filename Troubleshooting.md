Guide on how to solve potential issues.

# How to fix a missing prefab?

1. **Find the name of the missing prefab in the hierarchy window on the left (in red):**
<img src="https://github.com/HUMA-LabforAdvancedTechnologyinArch/HandTracking/assets/113041357/12fd3455-fb4b-42f1-83e0-43696784b705.png" width="80%">

2. **Search for the missing prefab by typing its name in the search bar of the project menu at the bottom:**
<img src="https://github.com/HUMA-LabforAdvancedTechnologyinArch/HandTracking/assets/113041357/cae776ef-9099-4c94-9244-c84f1e8315ba.png" width="80%">


3. **Right click on it and click on "reimport"**

# Mqtt Communication doesn't work?

1. **Open [HIVEMQ](https://www.hivemq.com/demos/websocket-client/)**

2. **Change the Host name to `broker.hivemq.com` and `CONNECT`**
<img src="https://github.com/HUMA-LabforAdvancedTechnologyinArch/HandTracking/assets/113041357/db1a3082-d477-4c9f-b7d4-6ced04cc70e0" width="80%">

3. **Subscribe to the correct topics according to your team**

   - Team A:  `/kitgkr_teamA_geometries/` and `/kitgkr_teamA_drawings/`
   - Team B:  `/kitgkr_teamB_geometries/` and `/kitgkr_teamB_drawings/`
   - You can subscribe to all of them 


<img src="https://github.com/HUMA-LabforAdvancedTechnologyinArch/HandTracking/assets/113041357/d29f4972-3116-4d65-91b0-64a0efdacb55" width="80%">

4. **When you send a message from Rhino to Unity and vice versa, this message should appear in the Messages section**

   If it doesn't appear you should `disable the firewall` of the device that sends the message.

![SendReceiveHivemq_reduced](https://github.com/HUMA-LabforAdvancedTechnologyinArch/HandTracking/assets/113041357/1043efe4-176c-4e30-a114-35fd139aff7b)

