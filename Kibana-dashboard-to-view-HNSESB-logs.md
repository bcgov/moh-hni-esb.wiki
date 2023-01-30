# Brief Description
The HNSESB application outputs the application logs to log files. But accessing these logs files via OpenShift is a cumbersome process. So in addition to log files, we have pushed the output of these logs to console as well. Users with the right access can check the console output in Kibana. This page provides information on
* How to access Kibana dashboard
* How to view the application logs
* How to search for specific logs

## Access Kibana dashboard
Users can access Kibana dashboard using same credentials as OpenShift platform either via OpenShift web console 
![](https://github.com/bcgov/moh-hni-esb/blob/main/wiki/images/LoggingLink.PNG)
or directly via URL: https://kibana-openshift-logging.apps.silver.devops.gov.bc.ca/app/kibana. 
All users with access to HNSESB project in OpenShift get access to Kibana dashboard

## View HNSESB Logs 
After logging in to Kibana platform, Users can import the logging dashboard via:

_Management --> Saved Objects --> Import --> Select file:  moh-hni-esb\openshift\kibana-resources\HNSESB-logging-dashboard.json_

After import is successful, users can check the logs via 'HNSESB Application logs' dashboard. 
![](https://github.com/bcgov/moh-hni-esb/blob/main/wiki/images/logging-dashboard-link.png)

This dashboard contains 4 visualizations:
* **HNSESB-messages-all-pods**: This visualization fetches log messages from all pods by using 'HNSESB-messages-all-pods' search Objects'. This search object gets messages from all pods with labels as 'hnsesb-argo-dev', 'hnsesb-argo-test', 'hnsesb-argo-sbx' and 'hnsesb-argo-prod' within the selected timeframe. In this example we used timeframe of last 12 hours. Users can expand the logs view by clicking ellipsis at top right of this panel.
* **metric-all-messages**: This visualization provides the sum of messages in selected timeframe.
* **metric-messages-per-pod**: This visualization provides break up of messages for each pod in selected timeframe. Users can click on a value to see messages from that pod.
* **pie-message-count-per-type**: This visualization provides a pie chart for type of messages (info, debug, warning, error). Users can click on any section of chart to see just those messages.

By default the timeline in Kibana dashboard is 15 minutes. You can change the value via 'Time range' at top right corner of the page.

![](https://github.com/bcgov/moh-hni-esb/blob/main/wiki/images/dashboard-detail-1.png)

## Searching for specific logs?
Kibana filter provides additional capabilities to search for specific logs for instance logs from a specific pod or all pods from same application. Users can add a filter to search for specific logs in the dashboard. There are number of options available in filter criteria ranging from kubernetes fields to kibana fields. Feel free to use any filter. This will not update the dashboard unless users 'Save' dashboard after adding any filter.

![](https://github.com/bcgov/moh-hni-esb/blob/main/wiki/images/dashboard-filter.png)

## Additional information
Kibana platform persists logs from the last 14 days only. For any older logs, users can connect with respective pod terminal and view the log files from logs folder.




